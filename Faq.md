**Q:** I created a solution with Pipeline - Github Actions and when running Nuke on the local computer I get an error:
![image](https://github.com/Nice3point/RevitTemplates/assets/20504884/982c6377-f4c1-41aa-bfc0-33dc7826cd2b)

**A:** The first is to create a git repository. Next, create an init commit. This is necessary because Github pipeline requires a local git repository

------

**Q:** What can I change in the Build.Configuration.cs file?

**A:** 

Version - sets the version for all projects and releases

Configurations - sets the names of the solution configurations that will be built when Nuke starts. Wildcards are available. For example `Release*` will build all configurations that begin with the word `Release`, which is `Release R23`, `Release R24`, etc.

Bundles - sets the projects for which the bundle will be created

InstallersMap - Sets the mapping between the installer project and the project for which the installer will be created. Multiple mappings are useful for large projects where you want to split projects into multiple msi install files

------

**Q:** How can I remove the Revit version table from the installer UI and install the software on all versions at once?

**A:** In the installer project, replace lines: 

`UI = WUI.WixUI_FeatureTree` with `UI = WUI.WixUI_InstallDir`

`project.RemoveDialogsBetween(NativeDialogs.WelcomeDlg, NativeDialogs.CustomizeDlg)` with `project.RemoveDialogsBetween(NativeDialogs.WelcomeDlg, NativeDialogs.InstallDirDlg)`