**Q:** What can I change in the Build.Configuration.cs file?

**A:** 

| Property       | Description                                                                                                                                                                                                                                      |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Version        | Sets the version for all projects and releases                                                                                                                                                                                                   |
| Configurations | Sets the names of the solution configurations that will be built when Nuke starts. Wildcards are available. For example `Release*` will build all configurations that begin with the word `Release`, which is `Release R23`, `Release R24`, etc. |
| Bundles        | Sets the projects for which the bundle will be created                                                                                                                                                                                           |
| InstallersMap  | Sets the mapping between the installer project and the project for which the installer will be created.                                                                                                                                          |

------

**Q:** How can I remove the Revit version table from the installer UI and install the software on all versions at once?

**A:** In the installer project, replace lines: 

`UI = WUI.WixUI_FeatureTree` with `UI = WUI.WixUI_InstallDir`

`project.RemoveDialogsBetween(NativeDialogs.WelcomeDlg, NativeDialogs.CustomizeDlg)` with `project.RemoveDialogsBetween(NativeDialogs.WelcomeDlg, NativeDialogs.InstallDirDlg)`