All templates are fully supported by dotnet. 
And you can use them in CLI or in your favourite IDE, such as **Visual Studio** or **JetBrains Rider**. 

More information about dotnet templates: https://github.com/dotnet/templating/wiki/Available-templates-for-dotnet-new

<!-- TOC -->
# Templates:
* [Revit AddIn](#revit-addin) - template for creating single dll add-in
* [Revit AddIn Application](#revit-addin-application) - template for creating an empty application for Revit add-in
* [Revit AddIn Module](#revit-addin-module) - template for creating an empty module for Revit add-in
* [Revit AddIn Solution](#revit-addin-solution) - template for creating a solution for Revit add-ins
<!-- TOC -->

# Revit AddIn

Suitable for single Dll add-ins.

Contains options for creating Revit libraries or add-ins with user interface. 
Support for multiple Revit versions and different versions of DotNet is available by default.

The template contains:

- Customized ribbon
- Customized .csproj file
- Customized .addin manifest
- Modal and modeless windows support uses WPF (optional)
- Includes Nice3point.Revit.Api libraries. [About](https://github.com/Nice3point/RevitApi)
- Includes Nice3point.Revit.Toolkit library. [About](https://github.com/Nice3point/RevitToolkit)
- Includes Nice3point.Revit.Extensions library. [About](https://github.com/Nice3point/RevitExtensions)
- Includes CommunityToolkit.Mvvm (optional). [About](https://docs.microsoft.com/en-us/windows/communitytoolkit/mvvm/introduction)
- Includes Microsoft.Extensions.DependencyInjection (optional). [About](https://learn.microsoft.com/ru-ru/dotnet/core/extensions/dependency-injection-usage)
- Includes Microsoft.Extensions.Hosting (optional). [About](https://learn.microsoft.com/ru-ru/dotnet/core/extensions/dependency-injection-usage)
- Includes Serilog library (optional). [About](https://github.com/serilog/serilog)

![изображение](https://github.com/Nice3point/RevitTemplates/assets/20504884/5a5a98c6-725a-48a5-ac5e-3aec889b47cb)

# Revit AddIn Application

Suitable for modular add-ins. Which involves multiple submodules and one main application that adds them to the Revit ribbon.

Support for multiple Revit versions and different versions of DotNet is available by default.

The template contains:

- Customized ribbon
- Customized .csproj file
- Customized .addin manifest

![изображение](https://github.com/Nice3point/RevitTemplates/assets/20504884/f44ccf0c-0a5e-4d47-874b-94ca0d5b0a85)

# Revit AddIn Module

Suitable for modular add-ins. Which involves multiple submodules and one main application that adds them to the Revit ribbon.

Support for multiple Revit versions and different versions of DotNet is available by default.

The template contains:

- Customized .csproj file
- Modal and modeless windows support uses WPF (optional)

Note: creating a project without UI based on this template will create a completely empty project, great for writing libraries for your plugins

![изображение](https://github.com/Nice3point/RevitTemplates/assets/20504884/457de472-21a2-4e5d-bb94-ce92158f1481)

# Revit AddIn Solution

Solution template. Suitable for enterprise development. Contains build system, installer, preconfigured folder structure.

The template contains:

- `Nuke` build system
- Auxiliary files like `.gitignore`, `Readme.md`, which are usually created in each solution
- Installer project
- CI\CD support
- "Run configurations" for JetBrains Rider

When creating a solution, be sure to check the box **"Put solution and project in the same directory"**.

**You should start creating a plugin using this solution template, and create all plugins in it, in the `source` folder**

### Nuke

Nuke is used to build a project for various configurations. In this case, for all specified Revit versions. It also allows you to automate other secondary processes, create an
installer, post news on Twitter after build, order pizza, etc.

You do not need to use Nuke to debug the project, it is only needed for the release.

More details about Nuke [here](https://github.com/nuke-build/nuke).

### Installer

WixSharp was chosen as the installer, it is, like Nuke, based on a console application, this helps to make the creation of the installer automated and connect it to Nuke.

More details about WixSharp [here](https://github.com/oleg-shilo/wixsharp).

![изображение](https://github.com/Nice3point/RevitTemplates/assets/20504884/51e8ca10-68fd-48a5-8bef-63bb7b49d142)