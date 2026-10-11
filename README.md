# Biblos Project API

Proyecto para desarrollar una plataforma para la gestión de ventas de libros de la librería **"Biblos"**.

## Objetivo

La plataforma debe:

- Mantener un **inventario** de los libros disponibles.
- Dar **seguimiento de los libros vendidos por días**.

## Estructura del repositorio

```
Biblos-Project-API/
├── Context/                       # Contexto
├── Controllers/                   # Controladores
├── Models/                        # Modelos
├── Properties/                    # Propiedades del proyecto
├── Repository/                    # Repositorios
├── .gitignore
├── APIBiblos.csproj               # Archivo de proyecto .NET
├── APIBiblos.sln                  # Solución de Visual Studio
├── Program.cs                     # Punto de entrada
├── Startup.cs                     # Configuración de la aplicación
├── WeatherForecast.cs             # Clase de ejemplo de la plantilla
├── appsettings.json               # Configuración
└── appsettings.Development.json   # Configuración para desarrollo
```

### Descripción de las carpetas

Según los nombres de las carpetas, el proyecto se organiza así:

| Elemento | Rol según su nombre |
|---|---|
| `Controllers` | Controladores que reciben las solicitudes |
| `Models` | Modelos del dominio |
| `Repository` | Repositorios de acceso a datos |
| `Context` | Contexto de datos |
| `Program.cs` / `Startup.cs` | Punto de entrada y configuración de la aplicación |
| `appsettings*.json` | Configuración general y de desarrollo |

## Tecnologías

El repositorio contiene un archivo `.csproj`, `Program.cs`, `Startup.cs` y `appsettings.json`, lo que indica un proyecto **.NET** de tipo API. La versión de .NET, el gestor de base de datos y las librerías utilizadas no se pueden confirmar solo con la vista del repositorio.

## Ejecución

> Esta sección se completará con datos confirmados de `APIBiblos.csproj` y `appsettings.json`.

Pasos generales:

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/Astra-Dev01/Biblos-Project-API.git
   ```
2. Abrir `APIBiblos.sln` en Visual Studio.
3. Revisar la configuración (cadena de conexión, etc.) en `appsettings.json` y `appsettings.Development.json`.
4. Ejecutar el proyecto.

## Información del proyecto

- **Autor / cuenta:** [Astra-Dev01](https://github.com/Astra-Dev01)
- **Rama principal:** `main`
- **Licencia:** no especificada en el repositorio
