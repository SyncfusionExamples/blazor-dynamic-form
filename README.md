# Blazor Dynamic Form Builder

Build dynamic forms in Blazor with automatic field generation from data annotations, integrated Blazor components ([TextBox](https://www.syncfusion.com/blazor-components/blazor-textbox), [DatePicker](https://www.syncfusion.com/blazor-components/blazor-datepicker), [NumericTextBox](https://www.syncfusion.com/blazor-components/blazor-numeric-textbox), [DropDownList](https://www.syncfusion.com/blazor-components/blazor-dropdown-list), [ComboBox](https://www.syncfusion.com/blazor-components/blazor-combobox)), and comprehensive client-side validation.

## Overview

This project showcases a powerful pattern for building data-driven forms in Blazor applications. Rather than manually declaring each form field, the `DynamicFormBuilderSample` uses reflection to inspect a model's properties and their data annotations, then dynamically generates the appropriate Blazor components.

The form automatically handles:
- **Field type detection** from `DataType` attributes
- **Component rendering** using Blazor's `RenderFragment` and component builder API
- **Two-way data binding** with reflection-based value expressions
- **Validation** through data annotations and validators
- **Multi-format support** for text, email, phone, dates, numbers, and custom dropdowns

## Features

- **Dynamic Form Generation** - Auto-generates forms from model properties using reflection
- **Multiple Input Types** - Text, email, phone, date picker, numeric fields, dropdown lists, and combo boxes
- **Data Annotations Validation** - Built-in validation through `DataType`, `Required`, `EmailAddress`, `Phone`, `Range` attributes
- **Integration** - Leverages Blazor components (TextBox, DatePicker, NumericTextBox, DropDownList, ComboBox)
- **Floating Labels** - Auto-floating labels for better UX
- **Component Builder Pattern** - Demonstrates advanced Blazor patterns with `RenderFragment` and reflection
- **Form Submission** - Ready-to-extend submit handling for data persistence

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DynamicFormBuilderSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DynamicFormBuilderSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

* [Online examples](https://blazor.syncfusion.com/demos/)
* [Documentation](https://blazor.syncfusion.com/documentation/getting-started/blazor-server-side-visual-studio)
* [Blog reference](https://www.syncfusion.com/blogs/post/spice-up-your-blazor-editform-with-syncfusion-blazor-components)