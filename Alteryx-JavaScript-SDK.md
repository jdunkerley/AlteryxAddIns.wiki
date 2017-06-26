# Beyond Alteryx Macros - Alteryx's JavaScript SDK: an unofficial guide

![Alteryx JavaScript](assets/alteryxJS/logo.jpg)

Since version 10.1 of Alteryx there has been an [HTML/JS SDK](https://inspiringingenuity.net/2015/12/03/htmlsdk/) built in for creating custom tools. I have spent some time digging around and thought would share some tips on getting started. As with all tools within Alteryx, there are two parts to the tools - a configuration UI and an engine. This guide is looking at the UI side of the API as it stands at version 11.0. **Please note, while I expect it to be fairly fixed, I cannot guarentee it won't change between versions as the SDK is still maturing**.

As a simple demo, the idea in this post is to have a custom tool which will add a new column of data with the default value of `Hello from JavaScript`. The user will be able to name the column and change the value added. In the next post, I will get down and dirty into the guts of the Formula tools callback and show you how to do preview and so forth.

This code in this is in [TypeScript](http://www.typescriptlang.org/) but there is no need to use it and you can work in vanila JavaScript if you prefer. As Alteryx's JavaScript engine is based on top of a recent version of the [V8 engine](https://en.wikipedia.org/wiki/Chrome_V8), you can use virtually all of the ES6/2015 features.

![v8 Engine](assets/alteryxJS/v8Engine.jpg)

## JavaScript within Alteryx

Version 11 of a Alteryx is a fantastic demonstration of combining a traditional [WinForms](https://msdn.microsoft.com/en-us/library/system.windows.forms(v=vs.110).aspx) applications with HTML5 pieces. It is impressively seamless and integrated into the experience. In the screenshot below, both the universal search and the new data insights within the Browse tool are both writen in HTML nad JavaScript.

![Designer in v11](assets/alteryxJS/designer11.jpg)

Various tools' property UIs have been rewritten to use most notably the Formula tool but also various of the R based tools (the Predictive and Prescriptive tools) amongst others. Within the designer, the [CEF](https://en.wikipedia.org/wiki/Chromium_Embedded_Framework) is used to run these components.

![Alteryx CEF](assets/alteryxJS/alteryxCEF.jpg)

Within the engine, there is no need for the graphical components but you can still run code written in JavaScript (as we will look at below). I could hazard a guess how they might have integrated here but it would be little more than a guess. My experimenting has had no difficulty working with it so will put it under the 'magic' category for now:

`Any sufficiently advanced technology is indistinguishable from magic.` *Arthur C Clarke*

One of the great features of the architecture of Alteryx, is that there is no need to use the same language to develop the engine pieces as you do the UI. Alteryx themselves write their core tools using C++ for the engine and C# or HTML for the UI. If you have existing .Net or C++ custom tools, you can upgrade the UI to use HTML. The only complication which can be a little fiddly is to match the required configuration format out of the JavaScript.

## Digging into the SDK

Most of this post's contents come from examing the source code of some of the pieces built into the Designer in version 11.0. If you want to take a look around, the first place to start is the `bin\HtmlPlugins` folder within Alteryx's installation folder. This is where all of the built-in plugins are placed. You will find different examples ranging from the simple RecordID (`AlteryxBasePluginsGui.RecordID.RecordID`) which calls onto a C++ based function, through to all the optimisation plugins which use and R based macros behind them, and onto the new Formula tool (`AlteryxBasePluginsGui.Formula.Formula`) with it's more advanced UI but still using the C++ code behind. There is also an example plugin in this folder (`JavascriptPluginExample`) which has lots of bits and pieces pointing you in the direction you might need to go.

The second location (and the one full of all the goodies) is `bin\RuntimeData\HtmlAssets\Shared\1\lib`. In here you will find all the source for the types used by the SDK. You can also find some of the unit test files within this folder (at least in the current version, I expect these will vanish in later versions). This gives an awful lot of insight into how to call the API and some of this guide is based on what I found examining these.

*While you are in here if you look a couple of directories above you will find the Data Breaker Easter Egg. After that all you need to do is work out how to start it within the designer!*

![Data Breaker](assets/alteryxJS/dataBreaker.jpg)

Looking around at the plug in widgets in this location, it is easy to see they are using React for creating UI components. This is great as it is pretty easy to use these widgets for building new tools UIs.

In order to make it a little bit easier to work with the SDK within TypeScript, I have stuck together a [type definition file](https://github.com/jdunkerley/AlteryxAddIns/blob/TableauWDC/Alteryx.d.ts) for the SDK as I see it. This is clearly not a first party supported file, so while I'll do my best to keep it inline with API and correct mistakes, I expect there will be a few mistakes in it! It is not looking at the widget components only the classes supporting them at present.

### Class Overview

The main class to start with is the `Alteryx` class. It is declared in the global space so you can access it as you need to. It has a few properties which tell you about the version of the engine and environment:

``` typescript
    export const AlteryxVersion: string // 11.0.6.28907
    export const SDKVersion: string // 10.1
    export const Platform: string // x64
    export const LibDir: string // C:\Program Files\Alteryx\bin\RuntimeData/HtmlAssets/Shared/
```

There is a function on it called `JsEvent`. This is the magic function to call into to C# environment allowing you to do such things as get values from the data flow, parse and evaluate formulae and so forth. That will be the subject of the next post.

The `Gui` property on the Alteryx object is where we can hook our custom tool into the lifecycle and do things. The class definition I have for it looks like:

``` typescript
    interface AlteryxGui {
        manager: Manager
        renderer: any

        Initialize(config: any): any
        GetConfiguration(): void
        SetConfiguration(args: any): any
        AttachObserver(): void

        getRecentAndSavedExpressions: () => void
        setRecentAndSavedExpressions: (expressions: recentAndSavedExpressions) => void

        BeforeLoad?: (manager: Manager, dataItems: AlteryxDataItems.DataItem[], json: any) => void
        AfterLoad?: (manager: Manager, dataItems: AlteryxDataItems.DataItem[]) => void
        BeforeGetConfiguration?: (json: any) => any
        Annotation?: (manager: Manager) => string
    }
```

This post will take a look at the `manager` in a moment. I haven't been using the `renderer` proprety but believe this can be used to help render the UI, something to look at down the road!

The first four functions (`Initialize`, `GetConfiguration`, `SetConfiguration` and `AttachObeserver`) are used by Alteryx C# based designer to set up the plugin and read the settings after use. `getRecentAndSavedExpressions` and `setRecentAndSavedExpressions` are for the Formula tool and I will cover these in the next post.

![Life cycle of an HTML designer](assets/alteryxJS/jsPluginLifeCycle.png)

The final four functions allow you to control the how the Xml configuration is converted into `AlteryxDataItems.DataItems` and then stored in the `manager` before being passed to any `plugin-widgets` or any other GUI parts. `BeforeLoad` is called prior to the page being rendered. Alteryx will have made an attempt to convert the Xml into a set of `DataItems`. A `DataItem` is just a class holding a value and allowing it to be observed so that on change associated HTML components can be updated. The `manager` is an `Manager` class which holds the set of `DataItem`s and is responsible for rendering back into JSON. More details on these classes below.

After `BeforeLoad` is called, the page is then loaded into the Chromium browser and then `AfterLoad` is called. This gives you another opportunity to perform any page initialisation you might need but knowing that the DOM elements will be available.

The user can then interact with the webpage to configure the tool. When they leave the page (for example by clicking onto another tool or running the workflow), then Alteryx will get the default annotation and read out the configuration to serialise it back to the Xml of workflow. First, it calls the `Annotation` method passing the `manager` back to the code and expecting a string to be returned containing the default annotation to be used.

Next, it serialises the `manager`'s DataItem values to a single JavaScript object. It then calls `BeforeGetConfiguration` passing the data structure in as `json.configuration` and the annotiaion as `json.annotation`. This allows you reshape the configuration object which is going to be saved into the Xml. If you are aiming to match the configruation of an existing tool this is the place to shuffle properties and shape as needed. For example, Alteryx often serialises boolean values into a 'value' attribute rather than being the InnerText of Xml element. The code below show the changes needed to the object to serialise it this way:

``` javascript
  json.Configuration.RegExExpression = [{
    '@value': json.Configuration.RegExExpressionTemp
  }]
  delete json.Configuration.RegExExpressionTemp
```

## The Manager Class

The Manager class has a couple of important roles. As touched on above, it manages the `DataItems` wihtin the UI but it also allows you access the meta data of incoming connections. The class looks like:

``` typescript
    export class Manager {
        constructor(incomingMetaInfo: any, renderer: any)

        GetDataItems(): AlteryxDataItems.DataItem[]
        GetDataItem(id: string): AlteryxDataItems.DataItem
        GetDataItemByDataName(name: string): AlteryxDataItems.DataItem
        AddDataItem(item: AlteryxDataItems.DataItem): void
        RemoveDataItem(item: AlteryxDataItems.DataItem): void
        RemoveDataItemByDataName(dataName: string): void

        GetMetaInfo(input: number[]): FieldListArray | FieldList | undefined
        GetMetaInfoCopy(input: number[]): FieldListArray | FieldList | undefined
        CreateField(name: string, type: FieldType, size?: number, scale?: number, source?: string, desc?: string): FieldInfoManual

        toolId: number
        toolName: string

        macroMode: boolean
        isFirstConfig: boolean
    }
```

You get the ability to read in your tool's id and name via properties. It also includes an `isFirstConfig` flag allowing you to set up default values more easily. The functions split into two parts - MetaData and DataItems.

### Data Items

The various `GetDataItem` functions allow you to access a `DataItem` representing one or more of the configuration properties. As you would expect you can also add (`AddDataItem`) and remove (either by item `RemoveDataIem` or by name `RemoveDataItemByDataName`) items as well. This collection of Dataitems will be used to form the configuration object which will be eventually be serialised into XML configuratuin within the workflow. The structure of a `DataItem` is:

``` typescript
    export class DataItem {
        constructor(dataname: string, id: string)

        dataName: string
        id: string
        suppressed: boolean

        getValue(): any
        setValue(newValue: any, updateWidgetUI?: boolean): void

        SetDependency(id: string, dataItem: DataItem): void
        GetDependency(id: string): DataItem

        BindDataChanged(func: (newValue:any) => void): void
        BindUserDataChanged(func: (newValue:any) => void): void

        StringToBoolean(input: string): boolean
        BooleanToString(input: boolean): string
    }
```

The `dataName` and `id` identify the `DataItem`. Both can be used to access the item within the manager. The `id` is used to name the property in the resulting configuration. So far I have found it easiest to have these two names be the same. The `suppressed` property stops the item being written out to the final configuration object.

The `getValue` and `setValue` functions give you access to the value of the `DataItem`. By using the `setValue` method, all obeservers are informed of an update via `DataChanged` (or `UserDataChanged` is user driven) events. The two bind functions allow you to hook onto changes to the value of the `DataItem` and change the UI appropriately. If you are using the `plugin-widgets`, they will automatically bind to these events and change appropriately.

The dependency functions within the `DataItem` class allow you to link items together and chain updates. I haven't seen much use of these by Alteryx within their plugins and haven't looked at these myself yet.

The remaining functions are really internal serialisation fixes. THe Alteryx XML serialisation of boolean values is to `True` and `False` where as JavaScript serialises to `true` and `false`. These function are just meant to help with this.

There are various specialised versions of the `DataItem` class. The first set ('Simple' ones) are for basic dta types. There are also a few specialised ones. The table below shows some of the various classes and the values they can hold:

| Class | Description |
|---|---|
| SimpleBool | boolean (True/False) values |
| SimpleString | free text value |
| SimpleInt | integer value (uses JS parseInt function internally to restrict) |
| SimpleFloat | floating point value (uses JS parseFloat function internally) |
| SimpleDate | Date value stored as a string (in yyyy-MM-dd format by default) *uses [moment.js](https://momentjs.com/) allowing for more formats as input* |
| SimpleTime | Time value stored as a string (in HH:mm:ss format by default) *uses [moment.js](https://momentjs.com/) allowing for more formats as input* |
| SimpleDateTime | Time value stored as a string (in yyyy-MM-dd HH:mm:ss format by default) *uses [moment.js](https://momentjs.com/) allowing for more formats as input* |
| StringSelector | Fixed list of possible string values (adds `StringList` functions to allow setting) | 
| MultiStringSelector | Fixed list of possible string values but choosing one or more as the value (extends `StringSelector`) |
| FileBrowseData | Either a file or folder name |
| FieldSelector | A Field Name from an incoming connection (read via `MetaData` and supporting type filtering, also allows for new fields) |
| FieldSelectorMulti | Multipe Field Name from an incoming connection (**does not** extend FieldSelector and there are some API differences) |

There are various other but these get into more specialised use. Also note, these haven't been added to the typings file yet:

* FormulaData: for the Formula tool
* LayoutData
* GridData
* SalesforceGridData
* SimpleGraph
* SimpleGraphData
* SimpleLineGraph

### Meta Data

Looking at the MetaData side, this allows you read in the details of fields coming from upstream. It is worth noting that it is not the job of the configuration UI to produce the meta data for the downstream tools - this is part of the engine's lifecycle. These functions are used internally by the `FieldSelector` items to create the list of fields.

The structure that is returned is a `FieldList` (or a `FieldListArray` which is just a collection of `FieldList`s). The `GetField` function allows you to get a `FieldInfo` object representing a single field. There are various `GetFieldList` functions which will get all or a filtered list (based on the value type) of fields. The code below shows the structure of the `FieldInfo`:

``` typescript
    export class FieldInfo {
        constructor (_name: string, _type: FieldType, _size: number, _scale: number, _source: string, _desc: string)
        strName: string
        strType: FieldType
        nSize: number
        nScale: number
        strSource: string
        strDescription: string
        GetFullSize(): string
    }

    export type FieldType = "Blob" | "Bool" | "Byte" | "Int16" | "Int32" | "Int64" | "FixedDecimal" | "Float" | "Double" | "String" | "WString" | "V_String" | "V_WString" | "Date" | "Time" | "DateTime" | "SpatialObj" | "Unknown"
```

This is a pretty exact copy of the structure you get in C++ of C# to deal with. The field's type is defined using `strType`, `nSize` and `nScale`. For most of the `FieldType`s the size and scale are not relevant. For string types (`String, V_String, WString, V_WString`) the size is used to determine the maximum size. For `FixedDecimal` then you need to use both `nSize` and `nScale`.

## Structure of a Plug In

Now, to creating a plug in. Alteryx will pick up plugins from the `bin/HtmlPlugins` folder within its install folder (we will cover an alternative installation using YXI files below). If you are like me then you have an admin install of Alteryx and this folder is protected by UAC. Fortunately, NTFS has the ability to create [Junction Points](https://en.wikipedia.org/wiki/NTFS_junction_point). To do this start a command prompt as an administrator, go to the `bin/HtmlPlugins` folder and use `mklink` to create a Directory Junction. For example:

![Command Promp](assets/alteryxJS/commandAsAdmin.jpg)

``` none
C:\WINDOWS\system32>cd "C:\Program Files\Alteryx\bin\HtmlPlugins"

C:\Program Files\Alteryx\bin\HtmlPlugins>mklink /J HelloFromJS D:\Repos\AlteryxAddIns\HelloFromJS
Junction created for HelloFromJS <<===>> D:\Repos\AlteryxAddIns\HelloFromJS
```

The first file we need to create in here is the XML configuration file which tells Alteryx how to load the plugin. It needs to be called the same as the folder followed by `Config.xml`. Add the following content:

``` XML
<?xml version="1.0"?>
<AlteryxJavaScriptPlugin>
  <EngineSettings EngineDll="HTML" EngineDllEntryPoint="HelloFromJS.html" SDKVersion="10.1"/>
  <GuiSettings Html="HelloFromJSGui.html" Icon="HelloFromJS.png" SDKVersion="10.1">
    <InputConnections>
      <Connection Name="Input" AllowMultiple="False" Optional="False" Type="Connection" />
    </InputConnections>
    <OutputConnections>
      <Connection Name="Output" AllowMultiple="False" Optional="False" Type="Connection" />
    </OutputConnections>
  </GuiSettings>
   <Properties>
    <MetaInfo>
      <Name>Hello from JavaScript</Name>
      <Description>Java Script example tool.</Description>
      <CategoryName>Developer</CategoryName>
      <SearchTags>javascript</SearchTags>
    </MetaInfo>
  </Properties>
</AlteryxJavaScriptPlugin>
```

This configuration file has various parts worth taking a quick look at.

### Entry Point

``` XML
  <EngineSettings EngineDll="HTML" EngineDllEntryPoint="HelloFromJS.html" SDKVersion="10.1"/>
```

This tells the engine the location and type of the engine plugin it needs to load and the entry point within it to run. In this case, we are going to load an HTML file in the same folder called `HelloFromJS.html`. You can call onto existing C++ based or .Net based plugins as well. The example below if from the formula tool. It uses the `AlteryxFormula` class within the `AlteryxBasePluginsEngine.dll`:

``` XML
  <EngineSettings EngineDll="AlteryxBasePluginsEngine.dll" EngineDllEntryPoint="AlteryxFormula" SDKVersion="10.1" />
```

This value is copied as is straight into the workflows XML configuration.

### Gui Settings and Connections

The attributes on the `GuiSettings` are for the designer side of Alteryx. These point to the entry point HTML and to the image that will be used in the toolbar. It also contains a list of the connections both incoming (`InputConnections`) and outgoing (`OutputConnection`). Each connection is defined by a single XML element with a few different attributes. The order they are listed in is the order they will be displayed on the tool.

| Attribute | Description |
| --- | --- |
| Name | Name of the connection |
| Type | Connection or Action |
| Label | Single letter label for connection  (Optional) |
| AllowMultiple | Boolean flag to allow multiple inputs for an input connection (Defaults to false, ignored on outputs) |
| Optional | Is it a required connection (Defaults to true) |

### Meta Data

## Installation in HTML Run

The easiest way to package and install 

### YXI Files

## What's Next