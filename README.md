# Blazor DataGrid Bind DataTable

## Overview

This sample demonstrates how to bind a `System.Data.DataTable` directly to a Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). Instead of using a strongly typed collection, the example creates and populates a `DataTable` and assigns it as the Grid's data source so that the Grid can automatically generate and display rows from tabular data. This approach is useful when data is obtained from legacy components, database APIs, reporting systems, or other sources that expose results as `DataTable` objects rather than typed business models.

## Features

- Uses the Syncfusion Blazor DataGrid (`SfGrid`) component to render tabular data.
- Demonstrates binding a `System.Data.DataTable` instance directly to the Grid data source.
- Shows how rows and columns stored in a `DataTable` can be displayed without creating a custom model class.
- Demonstrates runtime population of `DataTable` records before assigning the data source to the Grid.
- Provides a simple reference implementation for displaying dynamically generated tabular data in Syncfusion Blazor applications.
- Focuses specifically on DataTable-based binding rather than remote services, adaptors, or strongly typed collections.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DataTableSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DataTableSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For DataGrid data-binding documentation, see: https://help.syncfusion.com/grid-sdk/blazor/data-grid/data-binding/local-data#datatable-binding

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
