# **To explore, watch the video at the link below:**

[![Autodesk store bundle creation](http://dl4.joxi.net/drive/2021/09/25/0037/1994/2467786/86/14a980fd30.png)](https://www.youtube.com/watch?v=CkN0WExEDNY&list=PLERc90e9mgiXwgwDbozGl3Z0k99OBL3KQ)

# Description

You only need to create additional **Store** configuration if your code will differ from the main release, for example, you want to verify the authenticity of a license. Otherwise,
clear the **BundleConfiguration** constant in the **Build/Build.Properties.cs** file.

The configuration suffixes of the Installer project and the Main project must match for the build system to determine a match. That is, for the **Release R22 Store** project
configuration in the .csproj file, a **Release Store** configuration must be created in the .csproj file of the Installer project, where **Store** is a common suffix that is
specified in the **Build/Build.Properties.cs** file in the **BundleConfiguration** constant.