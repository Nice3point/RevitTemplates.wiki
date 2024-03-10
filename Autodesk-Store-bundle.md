To publish your application to the Autodesk Store, you need to prepare a bundle according to a certain [standard](https://damassets.autodesk.net/content/dam/autodesk/www/developer-network/app-store/revit/pdf/3%20Autodesk%20Exchange%20Publish%20Revit%20Apps%20-%20Preparing%20Apps%20for%20the%20Store_Guidelines.pdf). The template will create it for you, and pack it into a Zip
archive, you just have to upload it on the site.

## Nuke setup

- Open **Build/Build.Configuration.cs** file
- Update **Bundles** property

  ![image](https://github.com/Nice3point/RevitTemplates/assets/20504884/79696118-7aef-4991-a887-fb5cf4652b9b)

  Use the names of the projects that Nuke source generator creates

**Remarks**

- Requires set option "Bundle support" when creating the solution
- The builder will build the bundle including files from all dependencies. For example, RevitAddin1 project bundle will include Dependency2.dll and RevitAddin2 will include
  Dependency1.dll and Dependency2.dll.

![image](https://github.com/Nice3point/RevitTemplates/assets/20504884/84457cb3-4851-41ff-98b1-b889938c5f9a)

## Output files

```text
📂output
 ┗📜RevitAddIn.zip
   ┗📂RevitAddIn.bundle
     ┣📜PackageContents.xml
     ┗📂Contents
       ┣📂2020
       ┃ ┣📜RevitAddIn.addin
       ┃ ┗📂RevitAddIn
       ┃   ┗📜RevitAddIn.dll    
       ┗📂2021
         ┣📜RevitAddIn.addin
         ┗📂RevitAddIn
           ┗📜RevitAddIn.dll
```