# **To explore, watch the video at the link below:**
[![Autodesk store bundle creation](http://dl4.joxi.net/drive/2021/09/25/0037/1994/2467786/86/e8736797e3.png)](https://drive.google.com/open?id=10WuZmiKPvfHwHOm2rEFlMfzACFUwNzuX&authuser=nice3point%40gmail.com&usp=drive_fs)

# Description
Merging:
* Release build: all files marked as **AddinDll** will be merged into one file.
* Debug build: all files marked as **AddinDll** will be copied without merging.

Adding additional files:
* Add a new tag such as **AdditionalDll**.
* Mark the files you want to copy with them.
* Add a new Copy command with this tag.

Remember to use wildcards when adding libraries with similar names.
For example for a template 

`<AdditionalDll Include="$(TargetDir)System*.dll"/>`

all libraries starting with **System** will be copied:

![Copied](http://dl3.joxi.net/drive/2021/09/25/0037/1994/2467786/86/ea7a0fae72.png)

The System libraries are used as an example only, they can only be added to the assembly if they are missing from your .Net version.