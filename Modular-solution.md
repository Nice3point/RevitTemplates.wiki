For larger solutions, it is necessary to split the code into several projects. The idea is that one project will be responsible for adding buttons to the ribbon, another will
contain the UI, while the others will only contain external commands.

The templates provide a build of several projects in Nuke.

![image](https://github.com/Nice3point/RevitTemplates/assets/20504884/0c18a930-da4a-4767-9ed1-dd8d048d3028)

## Main project

The content of the main project depends entirely on the objectives of your project and the style of your architecture.

But here are some tips to help you:

- Keep **Application.cs** and manifest **.addin** files.
- Add dependencies to additional projects and update the Application.cs file by adding commands to the ribbon

  ```c#
  var panel = application.CreatePanel("Panel name", "RevitAddIn");
  
  var button1 = panel.AddPushButton<RevitAddin.Exporter.Command>("Export");
  button1.SetImage(RibbonImageUri);
  button1.SetLargeImage(RibbonLargeImageUri);
  
  var button2 = panel.AddPushButton<RevitAddin.Utils.Command>("Clean unused");
  button2.SetImage(RibbonImageUri);
  button2.SetLargeImage(RibbonLargeImageUri);
  ```

  - Open **Build.Configuration.cs** file and add this project to Bundles and InstallersMap if necessary

## Additional project

- Remove **Application.cs** file and manifest **.addin** from there.
- Open the .csproj file and remove `<Target Name="CopyFiles" AfterTargets="CoreBuild">` block.

**Remarks**

In general, the solution should have one main project with Application.cs files, and a manifest, and as many additional projects as you like

## Output files

```text
📂Root
 ┣📜RevitAddIn.addin
 ┗📂RevitAddIn
   ┣📜RevitAddIn.dll
   ┣📜RevitAddIn.UI.dll
   ┣📜RevitAddIn.Utils.dll
   ┣📜RevitAddIn.Exporter.dll
   ┣📜Dependency1.dll
   ┗📜Dependency2.dll
```
