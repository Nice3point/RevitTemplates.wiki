To create an add-in, you first need to create a solution, then create a project in the solution. The solution contains preconfigured configurations to support multiple Revit
versions, installer, build system. The project will contain code for interacting with Revit.

If you are using Visual Studio 2022 you can skip this article, all available options will be displayed when you create a solution/project.

When creating a solution, be sure to check the box **"Put solution and project in same directory"**.

Other IDEs such as Rider do not support user settings, so use the command line or the project will be created with default settings.

| IDE    | Template | Example                                                                                                         |
|--------|----------|-----------------------------------------------------------------------------------------------------------------|
| VS2022 | Solution | ![Image](https://user-images.githubusercontent.com/20504884/152126966-58cea5b5-bb50-4fce-bdfe-456e57537f68.png) |
| VS2022 | Add-in   | ![Image](https://user-images.githubusercontent.com/20504884/152127623-a0c18156-1917-40ca-824b-11f412e57044.png) |
| Rider  | Solution | ![Image](https://user-images.githubusercontent.com/20504884/152127958-38b0707c-b082-4097-9a59-0473c47d44c4.png) |
| Rider  | Add-in   | ![Image](https://user-images.githubusercontent.com/20504884/152128147-2706093c-f9dd-461f-a5d8-69bdaa4ac64a.png) |

If you use Rider and want to add support for custom parameters, put your thumbs up: https://youtrack.jetbrains.com/issue/RIDER-16759

# Creating a Project Using the Command Line

To view installed templates, enter the command: `dotnet new revit -l`

![](https://user-images.githubusercontent.com/20504884/172446133-7d91645a-9663-4054-8947-e3d92d737bf5.png)

The second column contains the name by which the template can be created. You can add `-h` to the command to view information about the template. To make it look
like `dotnet new revit-sln -h`.

![](https://user-images.githubusercontent.com/20504884/172446356-78d18e0c-9ff0-4d78-910f-eaaa8ba3ecbf.png)

You will see the available commands available when creating a template. They are needed so that your project is not cluttered with all unnecessary files. Your new project will be
configured for specific tasks. For example, to select a pipeline, you can enter `--Pipeline GitHub`, or you can enter the short version `-P github`. The parameter value is not
case-sensitive. The parameter name is case-sensitive, -p and -P are different. The default values are also indicated. If you do not write this parameter, the project will be
created with this value.

Use the standard option `-n` to specify the project name.

### Examples

The command `dotnet new revit-sln -n RevitAddIn -P azure -B true` will create a solution called RevitAddIn where projects can be built on Azure and published on the Autodesk Store.

The command `dotnet new revit-sln -n RevitAddIn` will create a solution with default settings (table below).

The command `dotnet new revit-addin -n RevitAddIn -A command -W modeless` will create an add-in called RevitAddIn with a modeless window, registered in the manifest as a Command.

The command `dotnet new revit-addin -n RevitAddIn` will create an add-in with default settings (table below).

# Solution template parameters

Template name: **revit-sln**

<table>
    <thead>
        <tr>
            <th>Parameter</th>
            <th>Description</th>
            <th>Value</th>
            <th>Description</th>
            <th>Default value</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="3">-P</td>
            <td rowspan="3">CI/CD pipeline</td>
            <td>None</td>
            <td>Without a pipeline. Build the package only on the local machine</td>
            <td rowspan="3">GitHub</td>
        </tr>
        <tr>
            <td>Azure</td>
            <td>Azure DevOps pipeline</td>
        </tr>
        <tr>
            <td>GitHub</td>
            <td>GitHub Actions pipeline</td>
        </tr>
        <tr>
            <td rowspan="2">-I</td>
            <td rowspan="2">Creates a project installer</td>
            <td>true</td>
            <td>Support enabled</td>
            <td rowspan="2">true</td>
        </tr>
        <tr>
            <td>false</td>
            <td>Support disabled</td>
        </tr>
        <tr>
            <td rowspan="2">-B</td>
            <td rowspan="2">Packs project files into a bundle. Used for uploading to Autodesk Store</td>
            <td>true</td>
            <td>Support enabled</td>
            <td rowspan="2">false</td>
        </tr>
        <tr>
            <td>false</td>
            <td>Support disabled</td>
        </tr>
    </tbody>
</table>

When creating a project with a pipeline, for Nuke to work on a local machine, upload the project to a remote repository.

# AddIn template  parameters

Template name: **revit-addin**

<table>
    <thead>
        <tr>
            <th>Short name</th>
            <th>Description</th>
            <th>Values</th>
            <th>Description</th>
            <th>Default value</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2">-A</td>
            <td rowspan="2">The type of add-in to be registered in the .addin manifest</td>
            <td>Application</td>
            <td>Registers plugin in .addin file as &lt;AddIn Type="Application"&gt;</td>
            <td rowspan="2">Application</td>
        </tr>
        <tr>
            <td>Command</td>
            <td>Registers plugin in .addin file as &lt;AddIn Type="Command"&gt;</td>
        </tr>
        <tr>
            <td rowspan="3">-W</td>
            <td rowspan="3">The type of window to be used by the add-in</td>
            <td>None</td>
            <td>The add-in will not use windows</td>
            <td rowspan="3">Modal</td>
        </tr>
        <tr>
            <td>Modal</td>
            <td>The add-in will have a window that is blocking Revit</td>
        </tr>
        <tr>
            <td>Modeless</td>
            <td>The add-in will have a window that does not block Revit</td>
        </tr>
        <tr>
            <td rowspan="2">-L</td>
            <td rowspan="2">Serilog support</td>
            <td>true</td>
            <td>Support enabled</td>
            <td rowspan="2">false</td>
        </tr>
        <tr>
            <td>false</td>
            <td>Support disabled</td>
        </tr>
    </tbody>
</table>

If your project name is different from the solution name, change the **Projects** property in the **Build/Build.Properties.cs** file.

If you used the command line to create, do not forget to connect the project to your solution:

![](http://dl4.joxi.net/drive/2021/11/17/0037/1994/2467786/86/3c957024f4.png)

# Recommendations

You can speed up the build of the solution by disabling build of unnecessary projects:

* Open Solution Properties.
* Disable the build of the **Build** project in all solution configurations.
* Make sure that the **Installer** project is built only in the **Installer** solution configuration.

Below are examples of solution and projects configurations:
| Section           | Example configurations                                                                                                                                      |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Solution          | ![](https://user-images.githubusercontent.com/20504884/172445415-7980cfc5-0bba-46d3-99af-f44f0ae2dc11.png)                                                                               |
| Installer project | ![](https://user-images.githubusercontent.com/20504884/172445510-66574343-7fca-439c-bfb2-3685d557a4c8.png)                                                                               |
| Main project      | ![](https://user-images.githubusercontent.com/20504884/172445526-ae4deec0-7cd3-427e-8fce-05df9aa1e55b.png) ![](https://user-images.githubusercontent.com/20504884/172445524-def10ede-da89-42ea-bd88-eadc8db2a203.png) |