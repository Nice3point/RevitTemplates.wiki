To publish your application to the Autodesk Store, you need to prepare a bundle according to a certain standard. The template will create it for you, and pack it into a Zip
archive, you just have to upload it on the site.

To create a bundle-enabled add-in, use the `-B true` parameter when creating a solution.

## Usage

- Create a solution with bundle support
- Create a new project
- Add project configurations
- Match solution configurations and project configurations
- Run Nuke

## Project setup

Open the .csproj file and add new configurations with the Store suffix.

```xml
<PropertyGroup>
    <Configurations>Debug R21;Debug R22</Configurations>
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

![](http://joxi.ru/MAjNXaMC1b33xA.png)

## Description

By default, Nuke will only create a bundle for **Store**-suffixed configurations, to change this behavior, change the **BundleConfiguration** property in the
**Build/Build.Properties.cs** file. If you do not need to change the code for publishing to the Autodesk Store, leave this field blank and do not add additional configurations.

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