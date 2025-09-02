# FileExchange Architecture

## Solution Structure

- **/src**: Main application code
- **/docs**: Documentation
- **/tests**: Unit and integration tests
- **/wwwroot**: Static assets (if any)

## Main Components

- **UI Layer**: .NET 9 MAUI Blazor Hybrid, MudBlazor, Tailwind CSS
- **File Conversion Services**: C# services for each file type conversion
- **Dependency Injection**: All converters registered in DI container
- **File Storage**: Temporary storage for uploads and converted files

## Conversion Flow

1. User uploads/selects a file
2. UI sends file and target format to backend
3. Backend selects appropriate converter service
4. File is processed and converted
5. Result is returned to UI for download

## Extensibility

- Add new converters by implementing a common interface
- Register new services in DI
- Update UI to expose new options

---

_For more, see `docs/overview.md` and code comments._
