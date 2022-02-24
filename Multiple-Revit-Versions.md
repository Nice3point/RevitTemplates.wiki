# Solution/Project

All projects use the SDK style of .csproj files. Fewer lines, easier automation.

Open the **.csproj** file of your project, here you can find 3 blocks that control Revit versions.

Note: edit the .csproj file only manually. Don't use project properties in your IDE.

### Solution configurations

A solution configuration defines which projects in the solution are build, and which project configurations are used for specific projects within the solution.

```xml
GlobalSection(SolutionConfigurationPlatforms) = preSolution
    Debug R19|Any CPU = Debug R19|Any CPU
    Debug R20|Any CPU = Debug R20|Any CPU
    Debug R21|Any CPU = Debug R21|Any CPU
    Debug R22|Any CPU = Debug R22|Any CPU
    Release R19|Any CPU = Release R19|Any CPU
    Release R20|Any CPU = Release R20|Any CPU
    Release R21|Any CPU = Release R21|Any CPU
    Release R22|Any CPU = Release R22|Any CPU
EndGlobalSection
```

### Project configurations

Project configurations create conditions for building for a specific version.

```xml
<PropertyGroup>
    <Configurations>Debug R19;Debug R20;Debug R21;etc</Configurations>
</PropertyGroup>
```

The configuration of the project must be matched to the configuration of the solution. 

![](https://user-images.githubusercontent.com/20504884/143718978-f4fc6fd8-a2c8-4a22-bc0f-49d0d542420f.png)

Solution and project configuration names may differ, but the templates use the same naming style to avoid confusion.

### Properties

Properties create conditions for automatically connecting the correct version of the Revit API, and compiling the project with supported methods and properties specific to that version.

```xml
<PropertyGroup Condition="$(Configuration.Contains('R19'))">
    <RevitVersion>2019</RevitVersion>
    <DefineConstants>$(DefineConstants);R19</DefineConstants>
</PropertyGroup>
```

------
Accordingly, to add new configurations when a new version of Revit is released or deleting old ones, you need to update these blocks. Add new solution and project configurations.
Copy properties block and update the values.

If there are a lot of configurations in the project, and you are not comfortable using horizontal scrolling, do something like this:

```xml
<Configurations>Debug R19;Debug R20;Debug R21;Debug R22</Configurations>
<Configurations>$(Configurations);Release R19;Release R20;Release R21;Release R22</Configurations>
```

To add dependencies, use Nuget [packages](https://www.nuget.org/profiles/Nice3point):

```xml
<ItemGroup>
    <PackageReference Include="Nice3point.Revit.RevitAPI" Version="$(RevitVersion).*"/>
    <PackageReference Include="Nice3point.Revit.RevitAPIUI" Version="$(RevitVersion).*"/>
</ItemGroup>
```

The Nuget package version must include wildcards `Version="$(RevitVersion).*"` to automatically include the correct version of the package, depending on the selected solution
configuration.

Why Nuget ? To support CI/CD pipelines. To build a project for Revit versions not installed on your computer.

# Code

To write code incompatible with different versions of Revit, use the directives **#if**, **#elif**, **#else**, **#endif**. Directives use constants. To distinguish between Revit
versions, we specified them in the .csproj file, they have the **R20**, **R21** style.

To write code for the required Revit version, switch the solution configuration to match the condition, otherwise the compiler will mark the code as unused and your IDE's
autocomplete will not work.

### Examples

```c#
#if R20
    UnitUtils.ConvertFromInternalUnits(69, DisplayUnitType.DUT_MILLIMETERS);
#else
    UnitUtils.ConvertFromInternalUnits(69, UnitTypeId.Millimeters);
#endif
```

```c#
#if R19 || R20
    UnitUtils.ConvertFromInternalUnits(69, DisplayUnitType.DUT_MILLIMETERS);
#else
    UnitUtils.ConvertFromInternalUnits(69, UnitTypeId.Millimeters);
#endif
```

```c#
#if R19 || R20
    UnitUtils.ConvertFromInternalUnits(69, DisplayUnitType.DUT_MILLIMETERS);
#elif R22
    UnitUtils.ConvertFromInternalUnits(69, UnitTypeId.Millimeters);
#endif
```