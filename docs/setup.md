# FileExchange Setup Guide

## Prerequisites

- .NET 9 SDK or later
- Visual Studio 2022+ (with MAUI workload) or VS Code
- Node.js (for Tailwind CSS)

## Initial Setup

1. **Clone the repository**
2. **Restore .NET dependencies**
   ```sh
   dotnet restore
   ```
3. **Install Node.js dependencies** (for Tailwind CSS)
   ```sh
   npm install
   ```
4. **Build the project**
   ```sh
   dotnet build
   ```
5. **Run the project**
   ```sh
   dotnet run
   ```

## Troubleshooting

- Ensure all workloads are installed: `dotnet workload install maui`
- For Tailwind CSS, ensure Node.js is in your PATH
- Check for missing NuGet packages and restore as needed

---

_See `docs/overview.md` for project details._
