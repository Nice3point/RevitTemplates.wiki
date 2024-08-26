In this guide, we will walk you through each step of working with templates, from installation to deployment.

You will learn how to create a project, debug an application, and build an installer. All steps are demonstrated using JetBrains Rider IDE. 
If you’re using Visual Studio, don’t worry—the steps are nearly identical.

## Table of content:

* [Installation](#installation)
* [Create a New Project](#create-a-new-project)
  * [Project Wizard Options:](#project-wizard-options)
  * [Configuring the Solution:](#configuring-the-solution)
  * [Debugging:](#debugging)
* [Creating Additional Modules](#creating-additional-modules)
  * [Create a New Project:](#create-a-new-project-1)
  * [Adding a New Module:](#adding-a-new-module)
  * [Linking the Module:](#linking-the-module)
* [Creating a Solution. Build an installer](#creating-a-solution-build-an-installer)
  * [Create a New Solution:](#create-a-new-solution)
  * [Solution Setup:](#solution-setup)
  * [Customizing the Build System:](#customizing-the-build-system)
  * [Building the Installer:](#building-the-installer)
  * [Running the Build:](#running-the-build)

## Installation

To install templates, simply run the following command in your terminal:
`dotnet new install Nice3point.Revit.Templates`

![изображение](https://github.com/user-attachments/assets/1a8edc40-26bc-43a4-a8b8-d3bb5ec3c87d)

The templates will be installed, and you're ready to use.

## Create a New Project

To create a new project, click **New Solution** in Rider or **Create a new Project** if you are using Visual Studio:

![изображение](https://github.com/user-attachments/assets/02c10b90-5819-4635-8a51-2c8f50a90340)

### Project Wizard Options:
1. Select the desired [template](https://github.com/Nice3point/RevitTemplates/wiki/Templates), such as Revit Addin for a single-project add-in.
2. Name your project and choose the directory.
3. Choose additional settings, such as whether to include WPF. If unsure, stick with the default settings.

![изображение](https://github.com/user-attachments/assets/0dbfe226-ad35-4887-9c06-b584a4332dfa)

Your project is now ready to launch.

### Configuring the Solution:
1. Choose the appropriate solution configuration to compile for a specific Revit version.
2. **Debug R25** compiles the solution for Revit 2025. The last two digits indicate the Revit [version](https://github.com/Nice3point/RevitTemplates/wiki/Multiple-Revit-Versions).
3. **Run configurations** determine which application starts when debugging. Select your main application.
4. Start debugging by clicking the appropriate button. Revit will launch automatically.

![изображение](https://github.com/user-attachments/assets/9fe821f9-baf1-4bf0-ae13-27df1d812ba1)

### Debugging:

Debugging is seamless, with no additional setup required. To debug:
1. Set a breakpoint where you need to inspect the code.
2. Click the add-in button in the Revit ribbon.
3. The program will halt at the breakpoint, allowing you to inspect local variables.

![изображение](https://github.com/user-attachments/assets/a6f3e0f4-61df-4abe-b1e9-9d8bcf9605ae)

## Creating Additional Modules

For larger projects, a single-project solution may not be sufficient. 
Splitting your plugin into multiple modules is a best practice when managing unrelated processes.

To add another project to your solution, we will [use](https://github.com/Nice3point/RevitTemplates/wiki/Templates) the **Revit AddIn Module** and **Revit AddIn Application** templates.

### Create a New Project:
1. Select the [template](https://github.com/Nice3point/RevitTemplates/wiki/Templates), in this case, **Revit AddIn Application**, which has fewer settings and files than `Revit AddIn`.
2. Name the project and choose its directory.
3. Choose additional settings, such as adding DependencyInjection support. Use the defaults if you're unsure.

![изображение](https://github.com/user-attachments/assets/1207b4cf-dbf0-4d50-b9ed-e8de0c1fcc7d)

### Adding a New Module:

You will get a created application, however without modules, let's fix that.
Right-click on your solution and select **Add → New Project**:

![изображение](https://github.com/user-attachments/assets/c19045bc-4afa-43ef-aad5-beb27ab4d2cb)

Configure the new module:
1. Choose the **Revit AddIn Module** [template](https://github.com/Nice3point/RevitTemplates/wiki/Templates).
2. Name the module and select its directory.
3. Configure additional settings, like whether to include WPF.

![изображение](https://github.com/user-attachments/assets/4774aebc-d993-4326-aa6c-1df94c4e15fc)

### Linking the Module:

Add a reference to this module in your main project:

![изображение](https://github.com/user-attachments/assets/6a610f5c-fc7f-4993-9953-c6613bd20e5b)

You can now add an **ExternalCommand** to execute code from this module, which you can trigger with a button click from the Revit ribbon:

![изображение](https://github.com/user-attachments/assets/e9c97157-5773-4b22-ac43-953edeebd524)

## Creating a Solution. Build an installer

For enterprise-level development, you might need a more structured solution, including a build system and an installer.

### Create a New Solution:
1. Select the solution [template](https://github.com/Nice3point/RevitTemplates/wiki/Templates), in this case **Revit Addin Solution**.
2. Name the solution and choose the directory.
3. Configure additional settings, such as whether to include an installer. Defaults are fine if you’re unsure.

![изображение](https://github.com/user-attachments/assets/fced0ced-2985-4c9f-9ba1-0868f945ccc5)

### Solution Setup:

Your solution will include a pre-built folder structure, the **Nuke** build system, and a **Readme** file with user instructions.

Follow the steps from previous sections to add projects to this solution:

![изображение](https://github.com/user-attachments/assets/60e9f1de-ae57-45fe-971d-3e6bc5a3a2a6)

### Customizing the Build System:

Let's customize the build system:
1. In **Solution Items** you will find frequently used solution files, you can add your own there, but right now we need **Build.Configuration.cs**.
2. Update the **InstallersMap** property if your project name differs from the solution name. This maps "Installer project name" to "Add-in project name".
3. Autocomplete is available, select the desired project from the list.
4. Update the **Version** property for incremental builds (optional).

![изображение](https://github.com/user-attachments/assets/6dcbebcc-48d4-445a-92b8-d85da5b96850)

### Building the Installer:

To create an installer on your local machine, first install the **Nuke** Global Tool: 
`dotnet tool install Nuke.GlobalTool --global`.

![изображение](https://github.com/user-attachments/assets/12e25bf2-dfe4-4d84-9108-cc9a7e33322d)

### Running the Build:

1. Open the **Readme** file in your solution for instructions on building the installer, including publishing to GitHub.
2. Open a terminal.
3. Run the `nuke createinstaller` command. Alternatively, you can use the `Run configurations` in Rider to start the build process without using the terminal.

![изображение](https://github.com/user-attachments/assets/dbce742c-f363-4955-8190-d36d92b19a7f)

After a successful build, navigate to the solution folder:

![изображение](https://github.com/user-attachments/assets/8f7ced27-8b44-4c8f-b080-9f930d3f113d)

You will find the installer in the `output` directory:

![изображение](https://github.com/user-attachments/assets/08aa5bee-a76b-4dc2-ad7d-56e8c4cdb97b)

The build system is as flexible as possible, you can customize it to suit to your project usage.

Practice creating your plugins, and remember that templates are just a starting point. Your journey has just begun.