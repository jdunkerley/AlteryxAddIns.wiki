# Beyond Alteryx Macros - JsEvent, Value Previews and The Formula Tool #

This post continues looking into the UI side of the Alteryx HTML/JS SDK. Specifically, this looks at how to create preview values using some of the method found within the Formula Tool. As with the [last post](Alteryx-JavaScript-SDK), it is based on examining the workings in version 11.0 but I believe nothing has changed in 11.3.

Like most of the JS SDK, none of this is documenented yet and is all subject to change. I expect a lot of it is fairly fixed but as before - use at your own risk!

## Update to last post ##

I have expanded the functionality of the `CreateYXI` script. It now allows you to package multiple tools simultaneously. <TODO>

## The JsEvent Function ##

The key to all of this is the `JsEvent` function on the `Alteryx` object (defined within the global window scope):

```javascript
  export function JsEvent(jsonObject: string): void
```

The parameter this function takes is a JSON serialised object. The object must have `Event` property. It's value tells the .Net side of the designer what to do. This call is an asyncronous call. It will immediately return, and upon completion it will call a function specified in a `callback` property on this object. The other properties of the object depend on the value of `Event`.

As simple example - the code below will call the Alteryx password encryptor to encrypt `qwerty` and return the result to the console:

```javascript
Alteryx.JsEvent(JSON.stringify({
    "Event": "Encrypt",
    "text": "qwerty",
    "callback": "console.log"
}))
```

Below is a non-exhaustive list of events I know of:

- *Encrypt*: Encrypt a password string (`text` property)
- *Decrypt*: Decrypt an encrypted password string (`text` property)
- *FileBrowse*: Open a File browse window to get user to select a file **Note the callback property must be `Callback` for this event**
- *FolderBrowse*: Open a Folder browse and get user to select folder *Not sure works yet*
- *GetInputData*: Get input data from a connection *(covered below)*
- *GenerateFormulaExpressions*: Gets the functions and operators for expressions *(covered below)*
- *GetFormulaConstants*: Gets the constants available for expressions *(covered below)*
- *GetFormulaRecentAndSavedExpressions*: Gets set of recent and saved expression *(covered below)*
- *SaveFormulaRecentExpression*: Adds a recent expression to the collection *(covered below)*
- *SaveExpression*: Saves an expression *(covered below)*
- *DeleteSavedExpression*: Deletes a saved expression *(covered below)*
- *RenameSavedExpression*: Renames a saved expression *(covered below)*
- *TestExpression*: Test an expression with the formula tool and get result or error *(convered below)*

## The Formula Tool UI ##

Let's start by taking a look over the Formula tool UI:

![Formula Tool UI](assets/formulaTool/formula-tool.jpg)

There is a fair amount of functionality going on this small UI. It is a tabular design with 5 columns:

- Column 1: provides grips to allow reordering of steps
- Column 2: has an `˅` expand / `˄` contract caret for each step, a `+` to add a new step and then within the detail of a step some controls
- Column 3: shows the name of the field for the step
- Column 4: gives a value preview of the expression or if the formula has error the message from the parser
- Column 5: has a delete button to remove a step

I'm not going to look at how the outer container works, I am only really interested in the functioning of the detail view for a single step of the tool. FWIW, the outer container is an `Accordian` control and can probably be reused if you want. Looking at single step editor, it consists of three rows:

- Row 1: Expand / Contract, Field Name, Preview Value, Delete Step
- Row 2: Tool buttons, Formula editor
- Row 3: Data Type specifier

### Row 1 ###

![Formula Row 1](assets/formulaTool/formula-row-1.jpg)

This row gives you a top level overview of the step. In previous versions of Alteryx (prior to 11), this would have shown the expression of the formula but since the introduction of the HTML UI it now shows the value preview.

The first part is an expand / contract control for hiding or showing the rest of the details of this step. Whether expanded or contacted most of this row doesn't change. The only exception is the delete control is only visible when the step is expanded.

The second part is a field selector. This doesn't use the `PlugIn-Widget` field selector but is implement as a custom drop down. This is probably due to the multi-step nature of the formula tool and needing to including fields created in previous steps.

The next section will hold the value preview of the entered expression. If the expression is invalid then it will show the error from the parsing process there. I will describe creating the value preview below.

Finally, there is a delete button. This is only shown if the step's detail is expanded.

### Row 2 ###

![Formula Row 2](assets/formulaTool/formula-row-2.jpg)

This section of the formula editor consists of two parts: a set of buttons on the left and then main expression editor.

The buttons on the left are:

- Function List
- Field List
- Recent and Saved Expressions
- Save Expression

All four of these are interesting in that they invlove callbacks into the C# world in order to populate (or save) the values. Lets start by looking at the Function List.

![Function List](assets/formulaTool/function-list.jpg)

As Alteryx supports extensions of the function library this list is dynamic. This list is populated by `JsEvent` call to the `GenerateFormulaExpressions` event:

```javascript
Alteryx.JsEvent(JSON.stringify({"Event": "GenerateFormulaExpressions", "callback": "console.log"}))
```

This event doesn't take any arguments and it will callback to the specified function with an object with 3 properties: `FUNCTIONS`, `OPERATORS` and `CONDITIONALS`. Each of these properties contains and array of function definitions. For example:

![Binary And Defintiion](assets/formulaTool/binary-and.jpg)

While I doubt this particular flow will be useful (unless you want to implement a bespoke Filter tool UI) it gives a good overview of how these events work.

![Column and constant list](assets/formulaTool/existing-columns.jpg)

For the column and constant list a combination of methods is used. First, the exisitng columns comes from the meta data of the incoming connection. This availabile by the `manager` object covered in the previous post. If you are on a second or later step then new fields can be added. This is handled with the code itself. Finally the constants are accessed via a `JsEvent` call on the `GetFormulaConstants` event:

```javascript
Alteryx.JsEvent(JSON.stringify({"Event": "GetFormulaConstants", "callback": "console.log"}))
```

This will call back with an object containing two properties (`formulaConstants` and `questionConstants`) each with an array of constant meta data.

The last two buttons handle

### Row 3 ###

![Formula Row 3](assets/formulaTool/formula-row-3.jpg)

### Code Editor and Value Preview ###

## Omnibus Regex ##

## Adding Previews to Hello from JavaScript ##