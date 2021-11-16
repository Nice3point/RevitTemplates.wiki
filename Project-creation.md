Projects can be created both in the IDE and using the command line. But there is a limitation. Some IDEs do not support options when creating a project, and they will be created
with default settings. Therefore, using the command line is preferred. It's simple, believe me.



# Terminal commands

| Template            | Command                                   |
| ------------------- | ----------------------------------------- |
| Solution            | `dotnet new revit-sln -n RevitAddIn`      |
| Application Project | `dotnet new revit-addin -n RevitAddIn`    |
| Command Project     | `dotnet new revit-addin -n RevitAddIn -C` |

**RevitAddIn** - the name of your project.

Useful dotnet commands:

* To view the list of installed templates run the following command: `dotnet new revit -l`.
* To view the options available when creating a project run the following command: `dotnet new revit-addin -h`.
* To view the versions of installed templates run the following command: `dotnet new -u`.

# Important

* If your project name is different from the solution name, change the **Projects** property in the **build/Build.Properties.cs** file
* Before building the project, you need to edit the solution file. Make sure that the Installer project is built only in the Installer configuration, remove lines from other
  configurations. Below are examples of solution and projects configurations:

| Section             | Example configurations               |
| ------------------- | ------------------------------------ |
| Solution            | ![](https://i.imgur.com/LnnjYYu.png) |
| Installer project   | ![](https://i.imgur.com/uW9Wxjp.png) ![](https://i.imgur.com/OhVDh6m.png) |
| Main project        | ![](https://i.imgur.com/XpxVFcB.png) ![](https://i.imgur.com/53auQ0K.png) ![](https://i.imgur.com/TuVKQrZ.png)|

* Remove all unnecessary configurations from the solution, the **build** project should not build. The solution file might look like this:

| File   | Example                              |
| ------ | ------------------------------------ |
| .sln   | ![](https://i.imgur.com/3VQQtwQ.png) |