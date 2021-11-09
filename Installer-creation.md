# **To explore, watch the video at the link below:**

[![Installer creation](http://dl3.joxi.net/drive/2021/09/25/0037/1994/2467786/86/f694881c1d.png)](https://www.youtube.com/watch?v=TkbcDv4xiE4&list=PLERc90e9mgiXwgwDbozGl3Z0k99OBL3KQ)

# Description

Installers will be created for all configuration groups. For example, a **Release** configuration installer will be created for the **Release** project configuration of the
Installer project. To configure the **Release MyConfiguration** project, the **Release MyConfiguration** configuration installer of the Installer project will be created. To find
matches, the configurations of the projects specified in the Projects list of the **Build/Build.Properties.cs** file and the Installer project are analyzed.

If you support multiple versions of Revit, then for the project configurations **Release R20**, **Release R21**, **Release R22**, a general installer of the **Release**
configuration of the Installer project will be created, similarly for the project configurations **Release R20 MyConfiguration**, **Release R21 MyConfiguration**, **Release R22
MyConfiguration**, the **Release MyConfiguration** configuration installer of the Installer project will be created.