## Update log

master
-------

1. There is a `.vdproj` in the project, so you need to install the plugin `Microsoft Visual Studio Installer Projects 2022` for Visual Studio 2022.
2. Transfer the project to .NET Framework 4.8 automatically.
3. Solve the dependency problem.
4. Don't use Visual Studio to clone the project.

develop
-------

5. Use .NET Upgrade Assistant to upgrade tikzedt csproj.
6. PDFLibNET doesn't have a .NET 6 version yet.
7. WPF Apps may not run on macOS machines, see https://github.com/dotnet/wpf/issues/48, waiting for some alternatives.
