# ASP.NET Core Web API + React (Vite) & Microservices Setup Guide (VS Code)

A complete, end-to-end reference for building modern **ASP.NET Core Web APIs**, **React (Vite) frontends**, and **microservices** using **VS Code** and the **.NET CLI**—without needing Visual Studio.

> **Do you need Visual Studio?**
> No. Modern **.NET (8 / 9 / 10+)** is cross-platform and CLI-first. Visual Studio is only required for legacy `.NET Framework` or heavy Windows desktop apps (WPF/WinForms). For Web APIs, full-stack apps, and microservices, **VS Code + `dotnet` CLI** is fast, lightweight, and production-ready.

## 1. Prerequisites & VS Code Extensions

Verify that both runtimes are installed on your machine:

```bash
dotnet --version
node -v
npm -v
```

Install these extensions in **VS Code**:

- **C# Dev Kit** (Microsoft) — provides IntelliSense, debugging, test explorer, and Solution Explorer
- **C#** (Microsoft) — installed automatically with C# Dev Kit
- **REST Client** or **Thunder Client** — test API endpoints directly inside VS Code
- **Docker** (Microsoft) — optional, helpful for running PostgreSQL, Redis, or microservices locally

## 2. Mental Model: Node.js / Vite vs. ASP.NET Core

If you already know Node.js/Express and React (Vite), every .NET concept maps cleanly to tools you already use:

| Task | Node.js / Express / Vite | ASP.NET Core (.NET CLI) |
| :--- | :--- | :--- |
| Initialize project | `npm init -y` / `npm create vite@latest` | `dotnet new webapi -n Backend` |
| Project manifest | `package.json` | `Backend.csproj` |
| Package registry | npm | NuGet |
| Install package | `npm install <pkg>` | `dotnet add package <pkg>` |
| Restore dependencies | `npm install` | `dotnet restore` |
| App entry point | `index.js` / `server.js` | `Program.cs` |
| Dev server (hot reload) | `nodemon` / `npm run dev` | `dotnet watch run` |
| Environment config | `.env` | `appsettings.json` / `appsettings.Development.json` |
| Monorepo / workspace | npm workspaces | Solution file (`.sln`) |

## 3. End-to-End Full-Stack Setup (ASP.NET Core + React Vite)

### Step 1: Create Root Folder & Solution File

Create a single repository folder containing both the backend and frontend, and initialize a `.sln` file to group your .NET projects:

```bash
mkdir my-fullstack-app
cd my-fullstack-app

dotnet new sln -n MyFullstackApp
```

### Step 2: Scaffold the ASP.NET Core Web API

Use `--use-controllers` for an Express-like controller structure (omit it if you prefer Minimal APIs):

```bash
dotnet new webapi -n Backend --use-controllers
dotnet sln add Backend/Backend.csproj
```

This automatically generates:

- `Backend/Program.cs` — application startup, middleware, DI container, and routing
- `Backend/Controllers/` — route handlers (similar to Express routers/controllers)
- `Backend/Backend.csproj` — target framework and NuGet package references
- `Backend/appsettings.json` — configuration and connection strings
- `Backend/Properties/launchSettings.json` — local HTTP/HTTPS ports

### Step 3: Scaffold the React Frontend (Vite)

From the same root folder (`my-fullstack-app`), create your Vite React app:

```bash
npm create vite@latest frontend -- --template react
cd frontend
npm install
cd ..
```

### Step 4: Resulting Project Layout

- `my-fullstack-app/`
  - `MyFullstackApp.sln`
  - `.gitignore`
  - `Backend/`
    - `Controllers/`
    - `Models/` *(create as needed)*
    - `Services/` *(create as needed)*
    - `Data/` *(create for EF Core DbContext)*
    - `Program.cs`
    - `appsettings.json`
    - `Backend.csproj`
  - `frontend/`
    - `src/`
    - `index.html`
    - `vite.config.js`
    - `package.json`

### Step 5: Configure CORS in `Backend/Program.cs`

Allow your Vite dev server (`http://localhost:5173`) to call your ASP.NET Core API:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddOpenApi();

builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
    {
        policy.WithOrigins("http://localhost:5173")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.UseHttpsRedirection();
app.UseCors("AllowFrontend");
app.UseAuthorization();
app.MapControllers();

app.Run();
```

Example controller (`Backend/Controllers/HealthController.cs`):

```csharp
using Microsoft.AspNetCore.Mvc;

namespace Backend.Controllers;

[ApiController]
[Route("api/[controller]")]
public class HealthController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new { status = "ok", service = "ASP.NET Core API" });
    }
}
```

### Step 6: Call the API from React (Vite)

Create `frontend/.env` and set your backend URL (check the exact port in `Backend/Properties/launchSettings.json`):

```env
VITE_API_BASE_URL=http://localhost:5000
```

Fetch data in a React component (`frontend/src/App.jsx`):

```jsx
import { useEffect, useState } from "react";

export default function App() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch(`${import.meta.env.VITE_API_BASE_URL}/api/health`)
      .then((res) => res.json())
      .then((json) => setData(json))
      .catch((err) => console.error("API error:", err));
  }, []);

  return (
    <main>
      <h1>ASP.NET Core + React</h1>
      <pre>{data ? JSON.stringify(data, null, 2) : "Loading..."}</pre>
    </main>
  );
}
```

### Step 7: Run Both Servers Locally

Open two terminals in VS Code:

**Terminal 1 (Backend with hot reload):**

```bash
cd Backend
dotnet watch run
```

**Terminal 2 (Frontend with Vite):**

```bash
cd frontend
npm run dev
```

## 4. Common NuGet Packages Cheat Sheet

Run these inside your `Backend/` folder:

```bash
# Entity Framework Core + PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design

# JWT Authentication
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer

# Validation
dotnet add package FluentValidation.DependencyInjectionExtensions

# API Docs UI (Scalar)
dotnet add package Scalar.AspNetCore
```

## 5. Microservices Architecture Setup in VS Code

In a microservices setup, each service is an independent ASP.NET Core Web API project with its own `.csproj` (just like separate Node services with their own `package.json`), grouped under one `.sln` file for easy local management.

### Step 1: Scaffold Multiple Services & a Shared Library

```bash
mkdir my-microservices && cd my-microservices
dotnet new sln -n MyMicroservices

# Create independent services
dotnet new webapi -n src/Services/AuthService --use-controllers
dotnet new webapi -n src/Services/OrderService --use-controllers
dotnet new webapi -n src/Services/ProductService --use-controllers

# Create API Gateway
dotnet new webapi -n src/Gateway/ApiGateway

# Create Shared Contracts (DTOs, events, common helpers)
dotnet new classlib -n src/Shared/Shared.Contracts

# Link everything to the Solution file
dotnet sln add src/Services/AuthService/AuthService.csproj
dotnet sln add src/Services/OrderService/OrderService.csproj
dotnet sln add src/Services/ProductService/ProductService.csproj
dotnet sln add src/Gateway/ApiGateway/ApiGateway.csproj
dotnet sln add src/Shared/Shared.Contracts/Shared.Contracts.csproj
```

### Step 2: Reference Shared Contracts in Services

```bash
dotnet add src/Services/OrderService/OrderService.csproj reference src/Shared/Shared.Contracts/Shared.Contracts.csproj
dotnet add src/Services/ProductService/ProductService.csproj reference src/Shared/Shared.Contracts/Shared.Contracts.csproj
```

### Step 3: Set Up API Gateway with YARP

Instead of calling multiple service ports from React, route all traffic through **YARP** (Microsoft's reverse proxy library):

```bash
cd src/Gateway/ApiGateway
dotnet add package Yarp.ReverseProxy
```

Register YARP in `ApiGateway/Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();

app.MapReverseProxy();
app.Run();
```

Configure routes in `ApiGateway/appsettings.json`:

```json
{
  "ReverseProxy": {
    "Routes": {
      "auth-route": {
        "ClusterId": "auth-cluster",
        "Match": { "Path": "/api/auth/{**catch-all}" }
      },
      "orders-route": {
        "ClusterId": "orders-cluster",
        "Match": { "Path": "/api/orders/{**catch-all}" }
      }
    },
    "Clusters": {
      "auth-cluster": {
        "Destinations": {
          "d1": { "Address": "http://localhost:5001/" }
        }
      },
      "orders-cluster": {
        "Destinations": {
          "d1": { "Address": "http://localhost:5002/" }
        }
      }
    }
  }
}
```

### Step 4: Service Communication & Local Orchestration

- **Synchronous calls:** Use typed `HttpClient` (`IHttpClientFactory`) or **gRPC** for low-latency internal calls.
- **Asynchronous events:** Use **RabbitMQ** or **Kafka** with **MassTransit** for decoupled event-driven workflows (e.g., `OrderCreated` -> `InventoryUpdated`).
- **Running everything together locally:** Use **Docker Compose** (`docker-compose.yml`) to spin up services alongside PostgreSQL, Redis, and RabbitMQ, or explore **.NET Aspire** for native .NET orchestration and observability dashboards.

## 6. Pushing Your Setup to GitHub

Generate a clean `.NET` `.gitignore` at the repository root and append Node/Vite exclusions:

```bash
dotnet new gitignore
```

Make sure these lines are present in `.gitignore`:

```gitignore
# Node / Vite
node_modules/
frontend/dist/
frontend/.env
frontend/.env.local

# .NET build artifacts (already covered by dotnet new gitignore)
bin/
obj/
```

Initialize Git and push to GitHub:

```bash
git init
git add .
git commit -m "docs: add ASP.NET Core, React Vite, and microservices VS Code setup guide"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## 7. Quick CLI Reference

| Command | Purpose |
| :--- | :--- |
| `dotnet new list` | Show all available project templates |
| `dotnet build` | Compile the solution or current project |
| `dotnet watch run` | Run API with auto-reload on file changes |
| `dotnet test` | Run unit/integration tests |
| `dotnet ef migrations add Init` | Create a new EF Core database migration |
| `dotnet ef database update` | Apply pending migrations to the database |
| `dotnet clean` | Delete `bin/` and `obj/` build outputs |
