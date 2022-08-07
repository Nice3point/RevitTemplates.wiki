# Solution template

The template contains:

- Nuke build system.
- Run configurations for JetBrains Rider.
- Auxiliary files like .gitignore, Readme.md, which are usually created in each solution.
- Installer project.
- CI\CD support.

### Nuke

Nuke is used to build a project for various configurations. In this case, for all specified Revit versions. It also allows you to automate other secondary processes, create an
installer, post news on Twitter after build, order pizza, etc.

You do not need to use Nuke to debug the project, it is only needed for the release.

More details about Nuke [here](https://github.com/nuke-build/nuke).

### Installer

WixSharp was chosen as the installer, it is, like Nuke, based on a console application, this helps to make the creation of the installer automated and connect it to Nuke.

More details about WixSharp [here](https://github.com/oleg-shilo/wixsharp).

# AddIn template

The template contains:

- Customized ribbon.
- Customized .csproj file.
- Customized .addin manifest.
- Modal and modeless windows support.
- WPF support.
- Includes Nice3point.Revit.Api libraries. [About](https://github.com/Nice3point/RevitApi)
- Includes Nice3point.Revit.Toolkit library. [About](https://github.com/Nice3point/RevitToolkit)
- Includes Nice3point.Revit.Extensions library. [About](https://github.com/Nice3point/RevitExtensions)
- Includes Microsoft.Toolkit.Mvvm library. [About](https://docs.microsoft.com/en-us/windows/communitytoolkit/mvvm/introduction)
- Includes Microsoft.Xaml.Behaviors.Wpf library. [About](https://github.com/microsoft/XamlBehaviorsWpf)
- Includes Serilog library (optional). [About](https://github.com/serilog/serilog)