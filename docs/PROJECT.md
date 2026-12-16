# sample-aspnet

A small ASP.NET Core MVC sample application. It contains the default Home and
Privacy pages and demonstrates building and deploying an ASP.NET Core web app
with GitHub Actions.

> **Framework note:** The project targets `netcoreapp3.1` (.NET Core 3.1), which
> is out of support. Upgrade the target framework and deployment environment
> before using this application in production.

## Requirements

- .NET Core SDK 3.1
- Docker, if you want to build and run the container image

## Run locally

From the repository root, restore dependencies and start the web app:

```sh
dotnet restore
dotnet run --project sampleweb.csproj
```

The `sampleweb` launch profile configures the app to listen at
`https://localhost:5001` and `http://localhost:5000`. Browse to either address;
the default route opens the Home page. The Privacy page is available at
`/Home/Privacy`.

## Build and test

Build the solution with:

```sh
dotnet build
```

Run the test command used by CI with:

```sh
dotnet test
```

There is currently no separate test project in the repository.

## Run with Docker

Build the image and map the container's HTTP port to local port 8080:

```sh
docker build -t sampleweb .
docker run --rm -p 8080:80 sampleweb
```

Then open `http://localhost:8080`. The Dockerfile uses a multi-stage build and
publishes the application into an ASP.NET Core 3.1 runtime image.

## Project structure

| Path | Purpose |
| --- | --- |
| `Program.cs` | Creates and runs the web host. |
| `Startup.cs` | Registers MVC services and configures the HTTP pipeline and default route. |
| `Controllers/HomeController.cs` | Handles the Home, Privacy, and Error actions. |
| `Views/Home/` | Razor views for the Home and Privacy pages. |
| `Views/Shared/` | Shared layout, error page, and validation scripts. |
| `wwwroot/` | Static CSS, JavaScript, and browser-side libraries. |
| `appsettings.json` | Default logging levels and allowed-host configuration. |
| `Dockerfile` | Builds and packages the application as a container image. |
| `.github/workflows/` | Build and deployment workflow definitions. |

## Configuration

ASP.NET Core loads settings from `appsettings.json` and environment-specific
settings such as `appsettings.Development.json`. The application currently has
no database configuration. Supply environment-specific or secret values through
environment variables or the .NET user-secrets feature; do not commit
credentials to configuration files.

The launch profile sets `ASPNETCORE_ENVIRONMENT` to `Development`. In
development, the app shows the developer exception page; outside development,
it uses the `/Home/Error` handler and HSTS.

## GitHub Actions

- `dotnet.yml` restores, builds, tests, and publishes the app on pushes and pull
  requests targeting `main`; the published files are uploaded as an artifact.
- `azure-webapps-dotnet-core.yml` builds and publishes the app on pushes to
  `main` and on manual dispatch, then deploys it to Azure App Service. The
  workflow requires the `AZ_CREDENTIALS` repository secret to contain the Azure
  publish profile.
- `build-web.yml` is a reusable workflow that restores and builds the project.
- `main.yml` posts a comment when a new issue is opened.
