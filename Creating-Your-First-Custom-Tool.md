This is a walkthrough of creating a custom tool for Alteryx using the Omnibus framework. The tool we are going to create is an XML Input tool along the lines of the JSON Input tool.

It based on version 0.5.1 Nuget packages.

## Prerequisites
You will need to have a version of Visual Studio installed. [Visual Studio Community](https://www.visualstudio.com/vs/community/) edition should be perfectly fine, but screenshots in this post are from Visual Studio 2017 Professional.

You need to have Alteryx Designer installed on the same machine. The framework needs access to this to get the required DLLs. It will work with either an Admin or User install but will choose the Admin version if found over the User version.

The OmniBus Framework is built on top of .Net 4.5. As I believe this is a requirement for Alteryx (the GUI is a .Net application) if you have Alteryx installed it should be present.

The process was developed on Windows 10 and has dependencies on PowerShell version 3.0 or above. This was installed inside Windows 8 and can be downloaded for Windows 7 if needed.

## Getting Set Up
- Open Visual Studio [[https://github.com/jdunkerley/AlteryxAddIns.wiki/blob/master/assets/newTool/OpenVisualStudio.jpg|alt=Open Visual Studio]]

- Create a New C# Class Library Project (File => New Project... or Ctrl-Shift-N)
  - This must be a **Windows Classic Desktop**, not .Net Core or .Net Standard