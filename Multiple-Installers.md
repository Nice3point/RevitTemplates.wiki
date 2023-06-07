For larger solutions, the builder supports the creation of different installers for specific projects

## Nuke setup

- Open **Build/Build.Configuration.cs** file
- Update **InstallersMap** property

  ![image](https://github.com/Nice3point/RevitTemplates/assets/20504884/e85b3244-32ed-46ce-b53c-cc1f9e27e611)

  Use the names of the projects that Nuke source generator creates

**Remarks**

- Requires set option "Installer support" when creating the solution
- To create additional installer projects, you can copy an existing project
- The builder will build the installer including files from all dependencies. For example, RevitAddin1 project bundle will include Dependency2.dll and RevitAddin2 will include
  Dependency1.dll and Dependency2.dll

  ![image](https://github.com/Nice3point/RevitTemplates/assets/20504884/84457cb3-4851-41ff-98b1-b889938c5f9a)

## Output files

```text
📂output
 ┣📜RevitAddin1-1.0.0-SingleUser
 ┣📜RevitAddin1-1.0.0-MultiUser.msi
 ┣📜RevitAddIn2-1.0.0-SingleUser.msi
 ┗📜RevitAddIn2-1.0.0-MultiUser.msi
```