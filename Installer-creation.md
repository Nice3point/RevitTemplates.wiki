In the templates for Release configurations, the creation of an installer has been added. There are times when it is necessary to create several unique installers, one with a
license check, another with obfuscation, the third with the cut-out functionality and an installer without modifications. It's quite easy to do it.

## Solution configurations

First you need to add the configurations themselves, open the **.sln** file, and add the necessary ones. It is recommended that you edit the **.sln** file manually.

Add configurations for the main project, which should include the required revit versions, and installer configurations. This is necessary to separate different sections of code in
your program.

### Example

```text
GlobalSection(SolutionConfigurationPlatforms) = preSolution
    Debug R21|Any CPU = Debug R21|Any CPU
    Debug R22|Any CPU = Debug R22|Any CPU
    Release R21|Any CPU = Release R21|Any CPU
    Release R22|Any CPU = Release R22|Any CPU
    Release R21 Store|Any CPU = Release R21 Store|Any CPU
    Release R22 Store|Any CPU = Release R22 Store|Any CPU
    Release R21 Obfuscated|Any CPU = Release R21 Obfuscated|Any CPU
    Release R22 Obfuscated|Any CPU = Release R22 Obfuscated|Any CPU
    Release R21 Community|Any CPU = Release R21 Community|Any CPU
    Release R22 Community|Any CPU = Release R22 Community|Any CPU
    Installer|Any CPU = Installer|Any CPU
    Installer Store|Any CPU = Installer Store|Any CPU
    Installer Obfuscated|Any CPU = Installer Obfuscated|Any CPU
    Installer Community|Any CPU = Installer Community|Any CPU
EndGlobalSection
```

## Project configurations

Add configurations for the add-in project and the installer project. Solution configuration names do not have to be the same as project configuration names.

Assemblies for different versions of Revit will be grouped into one installer with the same configuration suffix.

Match solution configurations and project configurations. It is better to do it using IDE tools, so as not to make mistakes with project GUIDs.

![](http://dl3.joxi.net/drive/2021/12/07/0037/1994/2467786/86/c12402b011.png)
![](http://joxi.ru/brRMbo8FL91VLA.png)

Solution configuration should target specific project configurations. Turn off unused ones to speed up project build. More details about this are
written [here](https://github.com/Nice3point/RevitTemplates/wiki/Project-creation#recommendations).

### Example

#### AddIn project

```xml

<PropertyGroup>
    <Configurations>Debug R21;Debug R22</Configurations>
    <Configurations>$(Configurations);Release R21;Release R22</Configurations>
    <Configurations>$(Configurations);Release R21 Store;Release R22 Store</Configurations>
    <Configurations>$(Configurations);Release R21 Obfuscated;Release R22 Obfuscated</Configurations>
    <Configurations>$(Configurations);Release R21 Community;Release R22 Community</Configurations>
</PropertyGroup>
<PropertyGroup Condition="$(Configuration.Contains('Store'))">
<DefineConstants>$(DefineConstants);STORE</DefineConstants>
</PropertyGroup>
<PropertyGroup Condition="$(Configuration.Contains('Obfuscated'))">
<DefineConstants>$(DefineConstants);OBFUSCATED</DefineConstants>
</PropertyGroup>
<PropertyGroup Condition="$(Configuration.Contains('Community'))">
<DefineConstants>$(DefineConstants);COMMUNITY</DefineConstants>
</PropertyGroup>
```

#### Installer project

```xml

<PropertyGroup>
    <Configurations>Debug R21;Debug R22</Configurations>
    <Configurations>$(Configurations);Release R21;Release R22</Configurations>
    <Configurations>$(Configurations);Release R21 Store;Release R22 Store</Configurations>
    <Configurations>$(Configurations);Release R21 Obfuscated;Release R22 Obfuscated</Configurations>
    <Configurations>$(Configurations);Release R21 Community;Release R22 Community</Configurations>
</PropertyGroup>
```

It is not necessary to add constants for this project, the SDK will automatically generate a constant with the name of the configuration. We don't need to manage revit versions
here.

## Code

To change the code depending on the selected configuration, you must use constants and directives. Similar
to [Revit versioning](https://github.com/Nice3point/RevitTemplates/wiki/Multiple-Revit-Versions#code).

### Example

#### AddIn project

```c#
#if STORE
    if (!license.IsValid)
    {
        TaskDialog.Show("License", "License is not valid. Please contact support.");
        return Result.Cancelled;
    }
#elif OBFUSCATED
    var config = "C:\Obfuscator\config.xml";
#elif COMMUNITY
    var communityToken = "uas34SAdfkqwmdn43WSJdsfj";
#endif
```

#### Installer project

```c#
    var outFileNameBuilder = new StringBuilder().Append(OutputName).Append("-").Append(Version);
    //Additional suffixes for unique configurations add here
#if RELEASE_STORE
    outFileNameBuilder.Append("-Store");
#elif RELEASE_OBFUSCATED
    outFileNameBuilder.Append("-Obfuscated");
#elif RELEASE_COMMUNITY
    outFileNameBuilder.Append("-Community");
#endif
    var outFileName = outFileNameBuilder.ToString();
```

It is important for the installer to generate a new name for each configuration, otherwise the files will be overwritten on creation.

## Result

```text
📂output
 ┣📜RevitAddIn-1.0.0.msi
 ┣📜RevitAddIn-1.0.0-Store.msi
 ┣📜RevitAddIn-1.0.0-Obfuscated.msi
 ┗📜RevitAddIn-1.0.0-Community.msi
```