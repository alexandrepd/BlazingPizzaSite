# Blazing Pizza Site

An educational Blazor Server prototype exploring a pizza-ordering interface,
Razor components and SQLite persistence.

## Technology

- .NET 7 and ASP.NET Core Blazor Server
- Entity Framework Core and SQLite
- C#, Razor components and CSS

This is an incomplete learning project using .NET 7, which is out of support.
The home page's loading of pizza specials is currently commented out, so the
ordering flow should not be considered functional or production-ready.

## Run locally

Install the .NET 7 SDK, then from the repository root run:

```powershell
dotnet restore BlazingPizzaSite.sln
dotnet run --project BlazingPizzaSite.csproj --launch-profile http
```

Open [http://localhost:5034](http://localhost:5034). Press Ctrl+C to stop the
application. The URL can be changed in `Properties/launchSettings.json`.

The application uses `pizza.db` in the working directory. When the database
does not exist, the application creates it and seeds the pizza specials. The
repository also includes an existing SQLite database; work with a copy if you
want to preserve its contents.

## Project structure

- `Pages/` and `Components/`: Razor pages and reusable UI components.
- `Controllers/`: HTTP endpoints.
- `Data/` and `Model/`: database context, seed data and domain models.
- `wwwroot/`: static assets.

## Learning ideas

- Trace the intended order flow from the UI through the application state and
  identify what is needed to make it functional.
- Inspect the SQLite data model and see how the initial specials are created.
- Compare Blazor Server's interactive model with a client-side application.
