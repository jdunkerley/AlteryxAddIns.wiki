This is a walkthrough of creating a custom tool for Alteryx using the Omnibus framework. The tool we are going to create is an XML Input tool along the lines of the JSON Input tool.

It based on version 0.5.1 Nuget packages.

The TL:DR; sections will contain a few extra details. But feel free to skip!

## Prerequisites
You will need to have a version of Visual Studio installed. [Visual Studio Community](https://www.visualstudio.com/vs/community/) edition should be perfectly fine, but screenshots in this post are from Visual Studio 2017 Professional.

You need to have Alteryx Designer installed on the same machine. The framework needs access to this to get the required DLLs. It will work with either an Admin or User install but will choose the Admin version if found over the User version.

The OmniBus Framework is built on top of .Net 4.5. As I believe this is a requirement for Alteryx (the GUI is a .Net application) if you have Alteryx installed it should be present.

The process was developed on Windows 10 and has dependencies on PowerShell version 3.0 or above. This was installed inside Windows 8 and can be downloaded for Windows 7 if needed.

## Getting Set Up
- Open Visual Studio
[[assets/newTool/OpenVisualStudio.jpg|alt=Open Visual Studio]]

- Create a New C# Class Library Project (File => New Project... or Ctrl-Shift-N)
[[assets/newTool/NewProjectDialog.jpg|alt=New Project Dialog]]
  - This must be a **Windows Classic Desktop**, not .Net Core or .Net Standard
  - You need to target at least .Net 4.5 (as this is the version used by the framework)

- Add the following NuGet Packages:
  - Omnibus.Framework.GUI
  - Omnibus.Framework
  - Omnibus.Framework.Shared *This will be added when you add either of the first two*

  You can either do this using the Package Manager Console or via Manage Nuget Packages:
  - Right click on the Project and go to Manage Nuget Packages
  [[assets/newTool/ManageNugetPackages.jpg|alt=Manage Nuget Packages]]
  - Search for Omnibus
  - Click the Install button next to GUI and Framework to install
  [[assets/newTool/NugetOmnibus.jpg|alt=Nuget Omnibus Packages]]

  <hr width="80%" />

### TL:DR;

  - Installation of the Omnibus.Framework.Shared will do a couple of things to your project
    - It sets the target platform to be 64-bit
    - It will locate the Alteryx install directory and add a reference to AlteryxRecordInfo.dll
    - It also sets Copy local for this dll to be false

  - Installation of the Omnibus.Framework.GUI will do the following
    - It will set the debug action to start Alteryx within *Debug* mode
    - It will add *System.Drawing* and *System.Windows.Forms*
    - It will locate the Alteryx install directory and add a reference to AlteryxRecordInfo.dll
    - It also sets Copy local for this dll to be false
    - Finally it will set up and configure Install.bat and Uninstall.bat scripts
      - These will create a tool group with the project name
      - They are set to copy to the output directory on a build

  <hr width="80%" />