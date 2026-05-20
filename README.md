# RecetArreWeb

Frontend Blazor WebAssembly de RecetArre.

- **Backend API**: https://recetarre.somee.com
- **Sitio en vivo**: https://omarblancom03-sys.github.io/RecetArreWeb/

## Stack

- Blazor WebAssembly (.NET 8)
- Bootstrap

## Desarrollo local

```bash
cd RecetArreWeb
dotnet restore
dotnet run
```

La URL de la API local se configura en `RecetArreWeb/wwwroot/appsettings.Development.json`.

## Deploy

Automático vía GitHub Actions en cada push a `main`.
