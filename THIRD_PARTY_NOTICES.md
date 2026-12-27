# Third-party notices

The root LICENSE applies to the original MemGuardian.Next source code and documentation. It does not relicense any third-party component.

## Windows x64 self-contained releases

The desktop archive bundles the Microsoft .NET 8.0.31 runtime (including WPF and Windows Forms); the CLI archive bundles Microsoft .NET 8.0.31 without the desktop framework. The runtime packages are distributed under their upstream MIT license, with their applicable third-party notices and upstream copyright statements retained in the archive's `licenses/` directory.

- [Microsoft.NETCore.App.Runtime.win-x64 8.0.31](https://www.nuget.org/packages/Microsoft.NETCore.App.Runtime.win-x64/8.0.31): [upstream repository](https://github.com/dotnet/runtime/tree/v8.0.31).
- [Microsoft.WindowsDesktop.App.Runtime.win-x64 8.0.31](https://www.nuget.org/packages/Microsoft.WindowsDesktop.App.Runtime.win-x64/8.0.31) (desktop only): [WPF](https://github.com/dotnet/wpf/tree/v8.0.31) and [Windows Forms](https://github.com/dotnet/winforms/tree/v8.0.31).
- Windows system DLLs called through documented Win32 APIs are provided by the operating system and are not redistributed as part of the application.

## Source-build/test dependencies

The test project restores its dependencies from NuGet; the test dependencies are not shipped in the executable release archives. The respective upstream licenses apply:

- [Microsoft.NET.Test.Sdk 17.14.1](https://www.nuget.org/packages/Microsoft.NET.Test.Sdk/17.14.1): MIT.
- [xunit 2.9.3](https://www.nuget.org/packages/xunit/2.9.3): Apache-2.0.
- [xunit.runner.visualstudio 3.1.5](https://www.nuget.org/packages/xunit.runner.visualstudio/3.1.5): Apache-2.0.

Dependencies and their transitive components remain subject to their upstream licenses. When updating redistributable runtime versions, update the copied notices and document the version accordingly.
