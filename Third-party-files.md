By default, the **.dll** and **.addin** files are copied to the output project folder. But often it becomes necessary to add Nuget packages, localization files, configs and other
things. To add such files, you need to do three steps in the **.csproj** project file.

## Tagging third-party files

All files that will be copied to the Revit Add-ins folder and also added to the installer must be tagged. Initially, the .addin file is assigned the Tag **RootItem**, for the main
project file **AddinItem**.

```asxx
<ItemGroup>
    <RootItem Include="$(ProjectDir)*.addin" />
    <AddinItem Include="$(TargetDir)$(AssemblyName).dll" />
</ItemGroup>
```

You can add both individual files and groups of files. It makes sense to add different tag names only when the output folder is different. You can find the names of the dll files
in the **bin** folder.

### Example

```asxx
<ItemGroup>
    <RootItem Include="$(ProjectDir)*.addin" />
    <AddinItem Include="$(TargetDir)$(AssemblyName).dll" />
    <!--Files to copy to Revit add-ins folder-->
    <AddinItem Include="$(TargetDir)Azure.Core.dll" />
    <AddinItem Include="$(TargetDir)Azure.Data.Tables.dll" />
    <AddinItem Include="$(TargetDir)Azure.Storage.Common.dll" />
    <AddinItem Include="$(TargetDir)Azure.Storage.Files.Shares.dll" />
    <LocalizationDe Include="$(TargetDir)de\$(AssemblyName).resources.dll" />
    <DataItem Include="Resources\Data\congig.txt"/>
    <FamilyItem Include="Resources\Families\Family.rfa"/>
</ItemGroup>
```

Remember to use [wildcards](https://docs.microsoft.com/en-us/visualstudio/msbuild/how-to-select-the-files-to-build) when adding libraries with similar names. The example above can
be optimized to look like:

```asxx
<ItemGroup>
    <RootItem Include="$(ProjectDir)*.addin" />
    <AddinItem Include="$(TargetDir)$(AssemblyName).dll" />
    <!--Files to copy to Revit add-ins folder-->
    <AddinItem Include="$(TargetDir)Azure.*.dll" />
    <LocalizationDe Include="$(TargetDir)de\*" />
    <DataItem Include="Resources\Data\*"/>
    <FamilyItem Include="Resources\Families\*"/>
</ItemGroup>
```

Added all packages that start with Azure, added all files from the Data and Families folders.

## Tagging output directories

Initially, the structure of the output folders looks like this:

- The .addin manifest is located at the root, it is necessary for Revit to detect it.
- All other files are located in the folder that corresponds to the name of the project.

```asxx
<PropertyGroup>
    <RootDir>bin\AddIn $(RevitVersion) $(Configuration)\</RootDir>
    <AddinDir>$(RootDir)$(AssemblyName)\</AddinDir>
</PropertyGroup>
```

**RootDir** is a buffer folder where all marked files will be copied. Then an installer will be created based on it and the files will be copied to the Revit add-ins folder.

To keep the Revit add-ins folder clean, specify subdirectories based on the **AddinDir** tag only or his descendants.

### Example

```asxx
<PropertyGroup>
    <RootDir>bin\AddIn $(RevitVersion) $(Configuration)\</RootDir>
    <AddinDir>$(RootDir)$(AssemblyName)\</AddinDir>
    <DataDir>$(AddinDir)\Data</DataDir>
    <FamiliesDir>$(AddinDir)\Families</FamiliesDir>
    <LocalizationDeDir>$(AddinDir)\de</FamiliesDir>
</PropertyGroup>
```

## Copy Task

After we have marked all files and output folders, we need to add a task for Msbuild, copy the first to the second.

Reminder: syntax for calling item **@(ItemTag)**, property **$(PropertyTag)**.

```asxx
<Copy SourceFiles="@(RootItem)" DestinationFolder="$(RootDir)" />
<Copy SourceFiles="@(AddinItem)" DestinationFolder="$(AddinDir)" />
```

Establish the relationship between files and folders as you need.

### Example

```asxx
<Copy SourceFiles="@(RootItem)" DestinationFolder="$(RootDir)" />
<Copy SourceFiles="@(AddinItem)" DestinationFolder="$(AddinDir)" />
<Copy SourceFiles="@(DataItem)" DestinationFolder="$(DataDir)" />
<Copy SourceFiles="@(FamilyItem)" DestinationFolder="$(FamiliesDir)"/>
<Copy SourceFiles="@(LocalizationDe)" DestinationFolder="$(LocalizationDeDir)"/>
```

## Result

```text
📂Root
┣📂RevitAddIn
┃ ┣📂de
┃ ┃ ┗📜RevitAddIn.resources.dll
┃ ┣📂Data
┃ ┃ ┗📜congig.txt
┃ ┣📂Families
┃ ┃ ┗📜Family.rfa
┃ ┣📜Azure.Core.dll
┃ ┣📜Azure.Data.Tables.dll
┃ ┣📜Azure.Storage.Common.dll
┃ ┣📜Azure.Storage.Files.Shares.dll
┃ ┗📜RevitAddIn.dll
┗📜RevitAddIn.addin
```
