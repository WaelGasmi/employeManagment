# EmployeeManagement (Atelier 10 - Blazor Part 1)

Scaffolded from `Atelier 10 BLAZOR Part1.pdf` (text extracted with `pypdf`; screenshot-based code blocks were inferred).

## Structure

- `EmployeeManagement.Models/` - model class library (`Employee`, `Department`, `Gender`)
- `EmployeeManagement.Web/` - Blazor WebAssembly client

## What the atelier covers

- Blazor WebAssembly project setup
- Model classes in a shared class library
- `EmployeeList` component consuming a REST API through `IEmployeeService`/`EmployeeService`
- `EmployeeDetails` component with route parameter
- `EditEmployee` component with department dropdown bound from API data
- `Home` dashboard with employee/department stats and a link to the list
- `Delete` action from both the list and details pages

## Prerequisites / configuration

1. Run the Employee Web API first (the existing `EmployeeWebAPI` project in `C:\Studies\DotNet\Projects\EmployeeWebAPI` can be used).
2. Update the API base address in `EmployeeManagement.Web/Program.cs` if your API port differs. Current value: `https://localhost:7268/`.
3. Ensure CORS is enabled in the API for the Blazor client origin.
4. Ensure the API exposes:
   - `GET api/employees`
   - `GET api/employees/{id}`
   - `PUT api/employees/{id}`
   - `DELETE api/employees/{id}`
   - `GET api/departments`
   - `GET api/departments/{id}`
5. Add employee images under `EmployeeManagement.Web/wwwroot/images/` (the PDF references an `images` folder with employee photos).

## Run

```powershell
dotnet build .\EmployeeManagement.slnx
dotnet run --project .\EmployeeManagement.Web\EmployeeManagement.Web.csproj
```
