# Solution/Project

All projects use the SDK style of .csproj files. Fewer lines, easier automation.

Open the **.csproj** file of your project, here you can find 2 blocks that control Revit versions.

Note: edit the .csproj file only manually. Don't use project properties in your IDE.

#### Project configurations

Configurations create conditions for building for a specific version.

```xml
<PropertyGroup>
    <Configurations>Debug R19;Debug R20;Debug R21;etc</Configurations>
</PropertyGroup>
```

The configuration of the project must be matched to the configuration of the solution.

![Image](https://user-images.githubusercontent.com/20504884/143718978-f4fc6fd8-a2c8-4a22-bc0f-49d0d542420f.png)

#### Properties

Properties create conditions for automatically connecting the correct version of the Revit API, and compiling the project with supported methods and properties specific to that version.

```xml
<PropertyGroup Condition="$(Configuration.Contains('R19'))">
    <RevitVersion>2019</RevitVersion>
    <DefineConstants>$(DefineConstants);R19</DefineConstants>
</PropertyGroup>
```

------
Accordingly, to add new configurations when a new version of Revit is released or deleting old ones, you need to update these blocks. Add new configurations in the first block.
Copy the second block and update the values.

If there are a lot of configurations in the project, and you are not comfortable using horizontal scrolling, do something like this:

```xml
<Configurations>Debug R19;Debug R20;Debug R21;Debug R22</Configurations>
<Configurations>$(Configurations);Release R19;Release R20;Release R21;Release R22</Configurations>
```

Nuget package [Revit_API_x64](https://www.nuget.org/packages/Revit_API_x64) is used to connect dependencies to Revit libraries.

```xml
<ItemGroup>
    <PackageReference Include="Revit_API_x64" Version="$(RevitVersion).*"/>
</ItemGroup>
```

If you are missing the libraries in this package, or it does not support the required Revit versions, you can use another one without any problems. Just remember that the Nuget
version of the package must include wildcards `Version="$(RevitVersion).*"` to automatically include the correct version of the package, depending on the selected solution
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