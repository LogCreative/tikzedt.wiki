# Update log

master
-------

1. There is a `.vdproj` in the project, so you need to install the plugin `Microsoft Visual Studio Installer Projects 2022` for Visual Studio 2022.
2. Transfer the project to .NET Framework 4.8 automatically.
3. Solve the dependency problem in [2f412e9](https://github.com/LogCreative/tikzedt/commit/2f412e987e293cc1f814b1104ecc75b460dbd228).
4. Don't use Visual Studio to clone the project.

develop
-------

5. Use .NET Upgrade Assistant to upgrade tikzedt csproj.
6. PDFLibNET doesn't have a .NET 6 version yet.
7. WPF Apps may not run on macOS machines, see https://github.com/dotnet/wpf/issues/48, waiting for some alternatives.

maui
----
> macOS environment has been set up.
> try to use MAUI framework and rewrite the frontend interface.
