# **To explore, watch the video at the link below:**

| Template                                              | Video                                      |
| :---------------------------------------------------: | ------------------------------------------ |
| Application Project<br />`<AddIn Type="Application">` | [<img src="http://dl3.joxi.net/drive/2021/09/25/0037/1994/2467786/86/3aacea21b2.png" width="500"/>](https://www.youtube.com/watch?v=xctgRrpPQ6U&list=PLERc90e9mgiXwgwDbozGl3Z0k99OBL3KQ) |
| Command Project<br />`<AddIn Type="Command">`         | [<img src="http://dl4.joxi.net/drive/2021/11/10/0037/1994/2467786/86/ddfcd47f23.png" width="500"/>](https://www.youtube.com/watch?v=oJta7T7ogl0&list=PLERc90e9mgiXwgwDbozGl3Z0k99OBL3KQ) |

# Terminal commands

| Template            | Command                                   |
| ------------------- | ----------------------------------------- |
| Solution            | `dotnet new revit-sln -n RevitAddIn`      |
| Application Project | `dotnet new revit-addin -n RevitAddIn`    |
| Command Project     | `dotnet new revit-addin -n RevitAddIn -A Command` |

**RevitAddIn** - the name of your project.

# Description

* If you do not need a build system and installers, just create a new project based on the **Revit AddIn** template using the familiar tools of your IDE.
* For Nuke to work in terminal run the following command: `dotnet tool install Nuke.GlobalTool --global`.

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