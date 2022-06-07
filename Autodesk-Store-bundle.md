To publish your application to the Autodesk Store, you need to prepare a bundle according to a certain standard. The template will create it for you, and pack it into a Zip
archive, you just have to upload it on the site.

**If you enabled bundle support when creating a solution, it will be created for all Release configurations. No other action is required from you.**

If you want to override this behavior, for example add a license check and move it into a separate configuration, follow the instructions below.

- Add solution configurations
- Add project configurations
- Match solution configurations and project configurations
- Update Nuke config
- Run Nuke

## Project setup

Open the .sln file and add new configurations with the Store suffix.

```text
GlobalSection(SolutionConfigurationPlatforms) = preSolution
    Release R21|Any CPU = Release R21|Any CPU
    Release R22|Any CPU = Release R22|Any CPU
    Release R21 Store|Any CPU = Release R21 Store|Any CPU
    Release R22 Store|Any CPU = Release R22 Store|Any CPU
EndGlobalSection
```

Open the .csproj file and add new configurations with the Store suffix.

```xml
<PropertyGroup>
    <Configurations>$(Configurations);Release R21;Release R22</Configurations>
    <Configurations>$(Configurations);Release R21 Store;Release R22 Store</Configurations>
</PropertyGroup>
```

Add constants if you need to check a license or something else in your code.

```xml
<PropertyGroup Condition="$(Configuration.Contains('Store'))">
    <DefineConstants>$(DefineConstants);STORE</DefineConstants>
</PropertyGroup>
```

Match solution configurations and project configurations.

![](https://user-images.githubusercontent.com/20504884/172446740-82211e21-f29d-40ce-8df4-6d6984d9a593.png)

More details about the configurations [here](https://github.com/Nice3point/RevitTemplates/wiki/Multiple-Installer-Versions).

## Nuke setup

- Open **Build/Build.Properties.cs** file.
- Update **BundleConfiguration** field. Specify here the suffix of the configuration for which the bundle will be built.

For example, for the **Release R20 Store**, **Release R21 Store** configuration group, you must specify:

```c#
public const string BundleConfiguration = "Store";
```

## Result

```text
📂output
 ┗📜RevitAddIn.bundle.zip
   ┗📂Contents
     ┣📂2020
     ┃ ┣📜RevitAddIn.addin
     ┃ ┗📂RevitAddIn
     ┃   ┗📜RevitAddIn.dll    
     ┗📂2021
       ┣📜RevitAddIn.addin
       ┗📂RevitAddIn
         ┗📜RevitAddIn.dll
```