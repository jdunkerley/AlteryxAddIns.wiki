This is a walkthrough of creating a custom tool for Alteryx using the Omnibus framework. The tool we are going to create is an XML Input tool along the lines of the JSON Input tool.

It based on version 0.5.2 of the Omnibus.Framework Nuget packages.

I have Xml documentation on the code samples but this is optional.

The TL:DR; sections will contain a few extra details, but feel free to skip!

## Prerequisites

You will need to have a version of Visual Studio installed. [Visual Studio Community](https://www.visualstudio.com/vs/community/) edition should be perfectly fine, but screenshots in this post are from Visual Studio 2017 Professional.

You need to have Alteryx Designer installed on the same machine. The framework needs access to this to get the required DLLs. It will work with either an Admin or User install but will choose the Admin version if found over the User version.

The OmniBus Framework is built on top of .Net 4.5. As I believe this is a requirement for Alteryx (the GUI is a .Net application) if you have Alteryx installed it should be present.

The process was developed on Windows 10 and has dependencies on PowerShell version 3.0 or above. This was installed inside Windows 8 and can be downloaded for Windows 7 if needed.

## Getting Set Up

- Open Visual Studio [[assets/newTool/OpenVisualStudio.jpg|alt=Open Visual Studio]]
- Create a New C# Class Library Project (File => New Project... or Ctrl-Shift-N) [[assets/newTool/NewProjectDialog.jpg|alt=New Project Dialog]]
  - This must be a **Windows Classic Desktop**, not .Net Core or .Net Standard
  - You need to target at least .Net 4.5 (as this is the version used by the framework)
- Add the following NuGet Packages:
  - Omnibus.Framework.GUI
  - Omnibus.Framework
  - Omnibus.Framework.Shared *This will be added when you add either of the first two*

  You can either do this using the Package Manager Console or via Manage Nuget Packages:
  - Right click on the Project and go to Manage Nuget Packages [[assets/newTool/ManageNugetPackages.jpg|alt=Manage Nuget Packages]]
  - Search for Omnibus
  - Click the Install button next to GUI and Framework to install
  [[assets/newTool/NugetOmnibus.jpg|alt=Nuget Omnibus Packages]]

- After this your project should look like this:
  [[assets/newTool/Solution Explorer.jpg|alt=Project Layout]]

> ### TL:DR; Package Actions
>
> - Installation of the Omnibus.Framework.Shared will do a couple of things to your project
>   - It sets the target platform to be 64-bit
>   - It will locate the Alteryx install directory and add a reference to AlteryxRecordInfo.dll
>   - It also sets Copy local for this dll to be false
> 
> - Installation of the Omnibus.Framework.GUI will do the following
>   - It will set the debug action to start Alteryx within *Debug* mode
>   - It will add *System.Drawing* and *System.Windows.Forms*
>   - It will locate the Alteryx install directory and add a reference to AlteryxRecordInfo.dll
>   - It also sets Copy local for this dll to be false
>   - Finally it will set up and configure Install.bat and Uninstall.bat scripts
>     - These will create a tool group with the project name
>     - They are set to copy to the output directory on a build
>     - *I still have to see what happens when I upgrade the packages expect there will be a warning message*

## Creating The Required Classes

A custom tool consists of three parts:

- Configuration object
- Engine
- Plug In (The name of this class will be used by Alteryx in the tool bar)

I like calling the engine class *&lt;PlugIn&gt;Engine* and the configuration class *&lt;PlugIn&gt;Config.*

### Create the Configuration Class

- Remove the default *Class1.cs*
- Add a new class (Shift-Alt-C) with code like:

``` csharp
namespace OmniBus.XmlTools
{
    /// <summary>
    /// Configuration Class for <see cref="XmlInputEngine"/>
    /// </summary>
    public class XmlInputConfig
    {
        public override string ToString() => string.Empty;
    }
}
```

> ### TL:DR; Configuration Class
>
> This class will hold the configuration of the object. It is also responsible for creating the Default Annotation for the tool, using the ToString method of the class. To get started, we will just create an empty class returning an empty string:
>
> **Note:** The serialiser in the framework is pretty basic at the moment and can't cope with complex objects or properties. Currently just numeric types, strings and dates. This will be improved in the next version of the framework.

### Create the Engine Class

- Add another new class for the engine
- This needs to be derived from BaseEngine with a type argument of the Config type you created before.

``` csharp
using OmniBus.Framework;

namespace OmniBus.XmlTools
{
    /// <summary>
    /// Read An Xml File Into Alteryx
    /// </summary>
    public class XmlInputEngine : BaseEngine<XmlInputConfig>
    {
    }
}
```

> ### TL:DR; - Engine Class
>
> The engine class is the guts of the tool. The ***Omnibus.Framework*** package has a *BaseEngine&lt;TConfig&gt;* which has the interface needed by Alteryx *INetPlugIn*.

### Create the Plug In Class

- Add another class for the engine
- This needs to be derived from the BasePlugIn with type arguments of the Engine class and Config class you created.

``` csharp
using AlteryxGuiToolkit.Plugins;

using OmniBus.Framework;

namespace OmniBus.XmlTools
{
    /// <summary>
    /// Tell Alteryx About The Config And Engine
    /// </summary>
    public class XmlInput : BaseTool<XmlInputConfig, XmlInputEngine>, IPlugin
    {
    }
}
```

> ### TL:DR; Plug In Class
>
> This class tells Alteryx Designer about the class. The ***Omnibus.Framework.GUI*** package has a *BaseTool&lt;TConfig,TEngine&gt;* which will provide all the bootstrapping needed for Alteryx. It also will provide a PropertyGrid as a property grid for Alteryx.
>
> If you move to an HTML designer then this class isn't needed. However, for getting started and debugging this place holder class and GUI is an easy way forward.

## Install Into Alteryx And Check All Is Working

- Build In Debug Mode
- Go to the bin/Debug folder [[assets/newTool/BinDebug.jpg|alt=Debug Output]]
- Run Install.bat
- Accept In UAC
- Start Debugging within Visual Studio
- Alteryx Should Start and a new entry in the ribbon should be there [[assets/newTool/NewToolGroup.jpg|alt=new Tool Group]]
- It is helpful to pin this ToolGroup so you can easily get to it
- Exit Alteryx

> ### TL:DR; Install.bat
>
> - This batch file uses PowerShell to Request UAC and then calls *Scripts/Installer.ps1*.
> - The batch file specifies the name of the Ini file which will be written to Alteryx's *Settings\AdditionalPlugins\* folder (the 2nd parameter in the Argument list)
> - It also specifies the ToolGroup (the 3rd parameter) for Alteryx to add the tool.
> - The Ini file will tell Alteryx where to load the DLL from and where to place it in the ribbon:
>
> ``` batch
> [Settings]
> x64Path=C:\OneDrive\MyDocs\Visual Studio 2017\Projects\OmniBus.XmlTools\bin\Debug
> x86Path=C:\OneDrive\MyDocs\Visual Studio 2017\Projects\OmniBus.XmlTools\bin\Debug
> ToolGroup=OmniBus.XmlTools
> ```

## Add an Output Connection

- Go back to Engine class
- Add using statements for `OmniBus.Framework.Attributes` and `OmniBus.Framework.Interfaces`:

```csharp
using OmniBus.Framework.Attributes;
using OmniBus.Framework.Interfaces;
```

- Add a new Property of type *IOutputHelper* with a *get* and *set* called Output
- Add a CharLabel attribute with 'O' as a parameter to the class. It should look like:

```csharp
        /// <summary>
        ///     Gets or sets the output stream.
        /// </summary>
        [CharLabel('O')]
        public IOutputHelper Output { get; set; }
```

- Rerun the debugger
- Drag the new tool to workflow
- It should have an O output connection and the Configuration panel should show an empty Property grid. Alteryx won't be happy yet as the tool isn't ready yet (hence the error) [[assets/newTool/InitialTool.jpg|alt=Tool and Designer]]

> ### TL:DR; Connections In Omnibus Framework
>
> - The framework looks for all *IOutputHelper* properties as output connections
> - The `CharLabel` attribute is optional and adds a letter label if found
> - If you have more than one then ordering is by default by Property name
> - You can use an `Ordering` attribute to override the name ordering
> - While this walkthrough is not going to deal with Input connections, they work in a similar way
>   - The framework searches for `IInputProperty`
>   - They should be `readonly` auto properties (i.e. no `set` needed)
>   - The base constructor will set them up with instance classes
>   - There are events allowing you to hook into the life cycle from Alteryx
>   - *This will be covered in the next walkthrough*

## Return Metadata and a Mock row to Alteryx

- As we have no Input connections we need to override `PI_PushAllRecords` in the Engine class

> ### TL:DR; Engine Overrides
> - You can override various functions of the Engine [[assets\newTool\Overrides.jpg|alt=Available Overrides]]
> - This permits you to get to the raw Alteryx SDK if you need
> - `ShowDebugMessages` allows you turn on error trapping
>   - Override with a lambda expression returning `true` and extra details will be shown in the the Designer
> - If you override the `PI_Add` connections methods, you will need to call through to the base method for the framework to work correctly.
> - There isn't access to the `PI_Close` or the `PI_Init` methods.
>   - `OnInitCalled` allows you to do initialisation after the Framework has handled it.
>   - `OnCloseCalled` will be added in a later version