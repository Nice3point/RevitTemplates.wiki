To write code incompatible with different Revit versions, use the directives **#if**, **#elif**, **#else**, **#endif**.

To write code for the required Revit version, switch the solution configuration to match the condition, otherwise the compiler will mark the code as unused and your IDE's
autocomplete will not work.

Code specific to a specific API version, wrap it in a block:

```c#
#if REVIT2021
    //Your code here
#endif
```

The https://github.com/Nice3point/Revit.Build.Tasks package generates preprocessor directives automatically, just add this Nuget package to your project and you will get generated constants like `REVIT2025`, `REVIT2025_OR_GREATER`.

### Examples

To support the latest APIs in earlier Revit versions:

```c#
#if REVIT2021_OR_GREATER
    UnitUtils.ConvertFromInternalUnits(69, UnitTypeId.Millimeters);
#else
    UnitUtils.ConvertFromInternalUnits(69, DisplayUnitType.DUT_MILLIMETERS);
#endif
```

To support removed APIs in newer versions of Revit, you can invert the constant:

```c#
#if !REVIT2023_OR_GREATER
    var builtinCategory = (BuiltInCategory) category.Id.IntegerValue;
#endif
```

------

To add support for Revit API versions not included by default in templates, follow the steps below.

### Solution configurations

A solution configuration defines which projects in the solution are build, and which project configurations are used for specific projects within the solution.

To build a project for multiple versions of Revit, you need to add configurations for each version.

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

All projects use the SDK .csproj style

Note: edit the .csproj file only manually. Don't use project properties in your IDE.

```xml
<PropertyGroup>
    <Configurations>Debug R19;Debug R20;Debug R21;etc</Configurations>
</PropertyGroup>
```

The configuration of the project must be matched to the configuration of the solution.

![](https://user-images.githubusercontent.com/20504884/143718978-f4fc6fd8-a2c8-4a22-bc0f-49d0d542420f.png)

Solution and project configuration names may differ, but the templates use the same naming style to avoid confusion.

### Properties

Properties create conditions for automatically adding a right Revit API version of the Revit API, and compiling the project with supported methods and properties specific to that version.

```xml
<PropertyGroup Condition="$(Configuration.Contains('R19'))">
    <RevitVersion>2019</RevitVersion>
</PropertyGroup>

<ItemGroup>
    <PackageReference Include="Nice3point.Revit.RevitAPI" Version="$(RevitVersion).*"/>
    <PackageReference Include="Nice3point.Revit.RevitAPIUI" Version="$(RevitVersion).*"/>
</ItemGroup>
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

The Nuget package version must include wildcards `Version="$(RevitVersion).*"` to automatically include adding a right package version, depending on the selected solution
configuration.

Why Nuget ? To support CI/CD pipelines. To build a project for Revit versions not installed on your computer.