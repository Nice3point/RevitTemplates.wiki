For large solutions, you have to divide your code into several projects. The idea is for one project to be responsible for adding buttons to the ribbon, while others will only
contain external commands.

The templates provide a build of several projects in Nuke.

## External command project

A project with an external command must not contain any code associated with the ribbon.

- Create a new project and delete **Application.cs** file and manifest **.addin** from there.
- Open the .csproj file and remove the line `<RootItem Include="$(ProjectDir)*.addin"/>`. The .addin file should not be present in this project.
- To keep all your projects in one folder, change the line `<AddinDir>$(RootDir)$(AssemblyName)\</AddinDir>` to `<AddinDir>$(RootDir)$(SolutionName)\</AddinDir>`. We will refer to
  the name of the solution, because it is common for all projects.
- Add [tags](https://github.com/Nice3point/RevitTemplates/wiki/Third-party-files) to libraries and files that will be used only in this project. Adding shared libraries can cause
  duplication conflicts when creating an installer.

You can also move common business logic and UI into separate libraries that will be used by multiple projects.

### Example

Your .csproj might look like this

**Variant 1:** 

```xml
<Target Name="CopyFiles" AfterTargets="CoreBuild">
    <ItemGroup>
        <AddinItem Include="$(TargetDir)$(AssemblyName).*"/>
        <!--Files to copy to Revit add-ins folder-->
        <AddinItem Include="$(TargetDir)LibraryUsedOnlyByThisProjects1.dll" />
        <AddinItem Include="$(TargetDir)LibraryUsedOnlyByThisProjects2.dll" />
    </ItemGroup>

    <PropertyGroup>
        <RootDir>bin\AddIn $(RevitVersion) $(Configuration)\</RootDir>
        <AddinDir>$(RootDir)$(SolutionName)\</AddinDir>
    </PropertyGroup>

    <Copy SourceFiles="@(AddinItem)" DestinationFolder="$(AddinDir)"/>
    ...
</Target>
```

**Variant 2**

```xml
<Target Name="CopyFiles" AfterTargets="CoreBuild">
    <ItemGroup>
        <AddinItem Include="$(TargetDir)FileUsedOnlyByThisProject.txt" />
        <!--If you do not need to add third-party files, remove this Target-->
    </ItemGroup>

    <PropertyGroup>
        <RootDir>bin\AddIn $(RevitVersion) $(Configuration)\</RootDir>
        <AddinDir>$(RootDir)$(SolutionName)\</AddinDir>
    </PropertyGroup>

    <Copy SourceFiles="@(AddinItem)" DestinationFolder="$(AddinDir)"/>
    ...
</Target>
```

## External application project

An external application project must contain code that adds external commands to the ribbon.

- Create a new project and delete files except **Application.cs**, **.addin** manifest. This project will be used to link all libraries.
- Open the .csproj file and change the line `<AddinDir>$(RootDir)$(AssemblyName)\</AddinDir>` to `<AddinDir>$(RootDir)$(SolutionName)\</AddinDir>`.
- Add references to external command projects.
- Open the **Application.cs** file and provide a link to the type of external command when creating a button.



### Example

Your .csproj might look like this

**Variant 1**

```xml
<Target Name="CopyFiles" AfterTargets="CoreBuild">
    <ItemGroup>
        <RootItem Include="$(ProjectDir)*.addin" />
        <AddinItem Include="$(TargetDir)$(AssemblyName).*"/>
        <!--Files to copy to Revit add-ins folder-->
        <AddinItem Include="$(TargetDir)CommonLibrary1.dll" />
        <AddinItem Include="$(TargetDir)CommonLibrary2.dll" />
    </ItemGroup>

    <PropertyGroup>
        <RootDir>bin\AddIn $(RevitVersion) $(Configuration)\</RootDir>
        <AddinDir>$(RootDir)$(SolutionName)\</AddinDir>
    </PropertyGroup>
    
    <Copy SourceFiles="@(RootItem)" DestinationFolder="$(RootDir)" />
    <Copy SourceFiles="@(AddinItem)" DestinationFolder="$(AddinDir)"/>
    ...
</Target>
```

**Variant 2**

You can add libraries from all projects in only one project, because they are copied to the bin folder of the project they are connected to

```xml
<Target Name="CopyFiles" AfterTargets="CoreBuild">
        <ItemGroup>
        <RootItem Include="$(ProjectDir)*.addin" />
        <AddinItem Include="$(TargetDir)$(AssemblyName).*"/>
        <!--Files to copy to Revit add-ins folder-->
        <AddinItem Include="$(TargetDir)CommonLibrary1.dll" />
        <AddinItem Include="$(TargetDir)CommonLibrary2.dll" />
        <AddinItem Include="$(TargetDir)LibraryUsedOnlyByModule1.dll" />
        <AddinItem Include="$(TargetDir)LibraryUsedOnlyByModule2.dll" />
        <AddinItem Include="$(TargetDir)Module1.dll" />
        <AddinItem Include="$(TargetDir)Module2.dll" />
    </ItemGroup>

    <PropertyGroup>
        <RootDir>bin\AddIn $(RevitVersion) $(Configuration)\</RootDir>
        <AddinDir>$(RootDir)$(SolutionName)\</AddinDir>
    </PropertyGroup>
    
    <Copy SourceFiles="@(RootItem)" DestinationFolder="$(RootDir)" />
    <Copy SourceFiles="@(AddinItem)" DestinationFolder="$(AddinDir)"/>
    ...
</Target>
```

Your Application.cs might look like this

```c#
var panel = application.CreatePanel("Panel name", "RevitAddIn");

var button1 = panel.AddPushButton(typeof(Module1.Commands.Command), "Module1 command");
button1.ToolTip = "Tooltip";
button1.SetImage(RibbonImageUri);
button1.SetLargeImage(RibbonLargeImageUri);

var button2 = panel.AddPushButton(typeof(Module2.Commands.Command), "Module2 command");
button2.ToolTip = "Tooltip";
button2.SetImage(RibbonImageUri);
button2.SetLargeImage(RibbonLargeImageUri);
```

## Build project

To have Nuke include the files in the installer, open the **Build/Build.Properties.cs** file. In the Projects field, list the name of all projects that contain files for Revit (
projects based on the **revit-addin** template).

### Example

Your Build.Properties.cs might look like this

```c#
partial class Build
{
    readonly string[] Projects =
    {
        "RevitAddIn",
        "Module1",
        "Module2"
    };
    ...
}
```

You can also watch a [video](https://www.youtube.com/watch?v=IJC8WBLe0Nw&list=PLERc90e9mgiXwgwDbozGl3Z0k99OBL3KQ) with the process of creating such a solution. Some things from the
video may not be relevant for the current version of the templates.

## Result

```text
📂Root
 ┣📜RevitAddIn.addin
 ┗📂RevitAddIn
   ┣📜CommonLibrary1.dll
   ┣📜CommonLibrary2.dll
   ┣📜LibraryUsedOnlyByModule1.dll
   ┣📜LibraryUsedOnlyByModule2.dll
   ┣📜Module1.dll
   ┣📜Module2.dll
   ┗📜RevitAddIn.dll
```
