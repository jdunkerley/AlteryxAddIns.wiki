# Grouped Record ID Tool - Macro-Based

This post is the first of a new series aiming to demonstrate different ways to build the same Custom Tool. The goal is to create a tool which does the same as the RecordID tool but supports Grouping and Sorting. While this isn't a complicated thing to do within Alteryx, it will serve as a reasonable demonstration of the different options for building tools.

This post looks at first creating a workflow to do it, extracting a macro and then adding a JavaScript UI for it.

## Requirements

The RecordID UI looks like:

![Record ID UI](assets/recordIDMacro/recordid-ui.jpg)

The goal of the macro is to have all of this functionality:

- Choice of Field Name
- Choice of Initial Value
- Choice of Type (Int16, Int32, Int64, and String)
- Choice of Position (First or Last)

But also to add:

- Grouping Columns (the count restarts every time you change grouping)
- Sorting Columns (columns the data is sorted by within thw groups)

## Initial Test Workflow and Data

For a test data set, I chose to use house prices within the UK from 2016 as I wanted a reasonably large dataset (about a 1 million records) to work with. The [git repository](https://github.com/jdunkerley/AlteryxRecordID) accompanying this post has the [workflow](https://github.com/jdunkerley/AlteryxRecordID/blob/master/Example%20Workflow.yxmd) used to extract the data and the result [yxdb](https://github.com/jdunkerley/AlteryxRecordID/blob/master/2016PPData.yxdb?raw=true) used for testing. The cleansed data looks like:

```none
Contains HM Land Registry data © Crown copyright and database right 2017. This data is licensed under the Open Government Licence v3.0.
```

- *Transaction unique identifier* (String[38]): A reference number which is generated automatically recording each published sale. The number is unique and will change each time a sale is recorded.
- *Price* (Int32): Sale price stated on the transfer deed.
- *Date of Transfer* (Date): Date when the sale was completed, as stated on the transfer deed.
- *Postcode* (String[8]): This is the postcode used at the time of the original transaction.
- *PostCodeArea* (String[2])
- *PostCodeDistrict* (String[2])
- *PostCodeSector* (Byte)
- *PostCodeUnit* (String[2])
- *Property Type* (String[1]): D = Detached, S = Semi-Detached, T = Terraced, F = Flats/Maisonettes, O = Other
- *NewBuild* (Bool): Is it a Newly Built Property
- *Duration* (String[1]): F = Freehold, L= Leasehold
- *PAON* (V_String[64]): Primary Addressable Object Name. Typically the house number or name
- *SAON* (V_String[64]): Secondary Addressable Object Name.
- *Street* (V_String[64])
- *Locality* (V_String[64])
- *Town/City* (V_String[32])
- *District* (V_String[32])
- *County* (V_String[32])
- *PPDCategory Type* (String[1])

The goal is to create a *RecordID*, grouped by *County* and the *PostCodeArea* (i.e., resetting as you cross each group) and then sorted by *Price* descending. Fairly straightforward as a specific workflow:

![Example Workflow](assets/recordIDMacro/example-workflow.jpg)

In this workflow, I include the grouping fields in the Sort as well, which means the data is sorted only once. In Alteryx, anytime there is a grouping an implicit Sort is added to the workflow to create the grouped data. As Alteryx attaches metadata, it is aware of the way the data is sorted, so it is very efficient if the grouping matches the sort.

## Premature Optimisation

As an aside - a tale of premature optimisation! As I include a sort tool before the multi-row formula, I wondered if it was possible to remove the grouping to improve performance. First some experimenting with the sorting:

*Sort (Area, County, Price (desc)) matching with the grouping (Area, County):*

```none
 Input Data (2)         885589 records were read from "C:\Repos\AlteryxRecordID\2016PPData.yxdb"
 Browse (5)             885589 records
 Sort (3)               Profile Time: 2476.86ms, 59.74%
 Multi-Row Formula (4)  Profile Time: 956.73ms, 23.08%
 Input Data (2)         Profile Time: 507.26ms, 12.24%
 Browse (5)             Profile Time: 205.04ms, 4.95%
```

If we make the sort not include the grouping fields, the process is then considerably slower. This makes sense as effectively Alteryx has to perform two complete sort operations on the dataset:

*Sort (Price (desc)) matching with the grouping (Area, County):*

```none
 Input Data (2)         885589 records were read from "C:\Repos\AlteryxRecordID\2016PPData.yxdb"
 Browse (5)             885589 records
 Sort (3)               Profile Time: 3077.87ms, 48.51%
 Multi-Row Formula (4)  Profile Time: 2106.16ms, 33.19%
 Input Data (2)         Profile Time: 769.76ms, 12.13%
 Browse (5)             Profile Time: 391.12ms, 6.16%
```

Even a slight mismatch (e.g., County - descending) in the sort tool forces Alteryx to do a sort with impact on the performance. 

Next, I wondered, if we can take this even further. If we do the sort explicitly then we can remove the grouping from the Multi-Row and adjust the formula to look for a break in a group:

```none
IIF([Row-1:PostcodeArea] == [PostcodeArea] AND [Row-1:County]==[County],[Row-1:RecordID],0)+1
```

The odd thing here was this resulted in a much slower result than the original case:

```none
 Input Data (2)         885589 records were read from "C:\Repos\AlteryxRecordID\2016PPData.yxdb"
 Browse (5)             885589 records
 Sort (3)               Profile Time: 2851.47ms, 48.18%
 Multi-Row Formula (4)  Profile Time: 2067.09ms, 34.93%
 Input Data (2)         Profile Time: 771.59ms, 13.04%
 Browse (5)             Profile Time: 227.68ms, 3.85%
```

I guess that Alteryx parallelizes the processing of groups across multiple threads allowing for quicker net execution than the expression above which is forced into single threaded evaluation across the whole dataset.

Anyway back to the main point of this post... 

## Creating the Macro

The first step is to create a macro which recreates a RecordID tool without the grouping.

![Initial Macro](assets/recordIDMacro/initial-macro.jpg)

There is quite a lot going on in here:

- The Multi-Field tool creates a new field with the RecordID called `__RecordID__`.
- The Detour tool is used to move the new field to the beginning or the end.
- The two Select tools are used to rename the fields and set the type of the new fields.
- Finally, a Multi-Field tool is used to pad the value if a `String` or `WString` is the requested format. This works by looking at the type then trimming and padding as needed:

```none
IIF(
    [_CurrentFieldType_] = "String" OR [_CurrentFieldType_] = "WString",
    PadLeft(TRIM([_CurrentField_]),[#1],'0'),
    [_CurrentField_])
```

At this point the macro covers most of the functionality of the RecordID tool but lacks the initial value. To add this need to add a Numeric Up Down control and then drag the question output (the magnifiying glass) to the question input on on the Multi-Row formula. This makes the value of the control available as a constant in the expression ([#1]). The new formula becomes:

```none
IIF(ISNULL([Row-1:__RecordID__]),[#1],[Row-1:__RecordID__]+1)
```

Next to add the grouping. The List Box control allows for you to connect the input and select a set of fields from it. TO do this connect the question of the Macro Input to the List Box and then it should set itself up. Unfortunately to control the grouping we need to do a little more work. Looking at the XML in the sample workflow shows what the configuration needes to look like:

```xml
  <GroupByFields>
    <Field field="PostCodeArea" />
    <Field field="County" />
  </GroupByFields>
```

We can do this within an Action tool. In the List Box tool switch it to `Generate Custom List`. Next drag the output from the List Box to the Action input of the Multi-Row formula tool. This will automatically create an Action tool. To configure the Action tool choose the action `Update Raw XML with Formula` and select the `GroupByFields` node in the XML element to update tree view. The formula is a little fiddly:

```none
```

This takes the custom list and converts it to XML. Finally, select U