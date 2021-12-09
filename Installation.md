# Install Package

The templates are supplied as a Nuget package, the installation commands can be found: https://www.nuget.org/packages/Nice3point.Revit.Templates

Or use the universal one, which will install the latest version:

```console
  dotnet new -i Nice3point.Revit.Templates
```

Open Command Prompt, Powershell, or another terminal, paste the command and press Enter.

Templates installed via DotNet are supported by all IDEs.

# Install .Net SDK

Go to the website https://dotnet.microsoft.com/download, click the big blue button **"Download .NET SDK x64"** in the center of the screen, download and install the package. It is
needed to build the project.

# Install Nuke Global Tool

To run the Nuke build system on your local machine, enter the following command:

```console
dotnet tool install Nuke.GlobalTool --global
```

If you plan to build only on the server, you do not need this command.