# Repository Guidelines

## Project Structure & Module Organization

`CitasMedicas.sln` contains the ASP.NET Core MVC application in `CitasMedicas.Web/`. Start at `Program.cs` for application setup and routing. The existing home page uses `Controllers/`, `Models/`, and `Views/`. Static assets live in `wwwroot/`; `wwwroot/lib/` contains bundled third-party libraries.

Organize new business code by module: `MedicalCatalog/` for doctors and specialties, `Scheduling/` for availability, and `Appointments/` for bookings. Use module-local `Controllers/`, `Models/`, `Services/`, `ViewModels/`, and `Views/` as needed. `Infrastructure/` is reserved for shared infrastructure. Several module directories currently contain only `.gitkeep` files.

## Build, Test, and Development Commands

Run these commands from the repository root with the .NET 9 SDK installed.

- `dotnet restore CitasMedicas.sln` restores dependencies.
- `dotnet build CitasMedicas.sln` builds the solution.
- `dotnet run --project CitasMedicas.Web` starts the web application using its launch settings.
- `dotnet test CitasMedicas.sln` runs tests once a test project is added.

## Coding Style & Naming Conventions

Follow `CONVENTIONS.md` before implementing features. Use four-space indentation in C#, English identifiers, `PascalCase` for types and members, and `camelCase` for parameters and local variables. Name interfaces with an `I` prefix and asynchronous methods with an `Async` suffix. Keep controllers focused on HTTP handling and place business rules in services. No repository-specific formatter configuration is currently present.

## Testing Guidelines

No test project is currently included. Use xUnit for new automated tests and name tests after the behavior and expected result. Prioritize availability, booking confirmation, and duplicate prevention. Use integration tests with SQL Server or a faithful equivalent for database constraints and concurrency.

## Commit & Pull Request Guidelines

Recent commits use short Spanish descriptions. Prefer descriptive Conventional Commits as recommended in `CONVENTIONS.md`, such as `feat: add doctor catalog`. In pull requests, summarize the change, link the relevant issue when available, and report build and test results. Include screenshots for visible UI changes.
