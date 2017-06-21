# Beyond Alteryx Macros - Alteryx's JavaScript SDK: an unofficial guide

![Alteryx JavaScript](assets/alteryxJS/logo.jpg)

Since version 10.1 of Alteryx there has been and [HTML/JS SDK](https://inspiringingenuity.net/2015/12/03/htmlsdk/) built in. I have spent some time digging around and thought would share some tips on getting started. This guide is based on the API as it stands at version 11.0. While I expect it to be fairly fixed I cannot guarentee it would change between versions.

For the sake of creating a simple demo, the idea is to have a plug in which will allow you to evaluate a JavaScript templated string based on the rows of the data.

![v8 Engine](assets/alteryxJS/v8Engine.jpg)

This post will be based in [TypeScript](http://www.typescriptlang.org/) but there is no need to use it and you can work in vanila JavaScript if you prefer. As Alteryx JavaScript engine is based on top of a modern version of the [V8 engine](https://en.wikipedia.org/wiki/Chrome_V8), you can use virtually all of the ES6/2015 features.

## JavaScript within Alteryx

Version 11 of a Alteryx is a fantastic demonstration of combining a traditional [WinForms](https://msdn.microsoft.com/en-us/library/system.windows.forms(v=vs.110).aspx) applications with HTML5 pieces. It is impressively seamless and integrated into the experience. In the screenshot below, both the universal search and the new data insights within the Browse tool are writen in HTML5 pieces.

![Designer in v11](assets/alteryxJS/designer11.jpg)

Various tools' property UIs have been rewritten to use most notably the Formula tool but also various of the R based tools (Predictive and Prescriptive) amongst others. Within the designer, they use the [CEF](https://en.wikipedia.org/wiki/Chromium_Embedded_Framework) to use components writen in HTML and JavaScript.

![Alteryx CEF](assets/alteryxJS/alteryxCEF.jpg)

Within the engine, there is no need for the graphical components but you can still run code written in JavaScript (as we will look at below). I could hazard a guess how they might have integrated here but it would be little more than a guess. My experimenting has had no difficulty working with it so will put it under the 'magic' category for now:

`Any sufficiently advanced technology is indistinguishable from magic.` *Arthur C Clarke*

## Digging into the SDK

Most of this post's contents come from examing the source code of some of the pieces built into the Designer in version 11.0. If you want to take a look around the first place to start is the `bin\HtmlPlugins` folder within the installation folder. This is where all of the built in plug ins are placed. You will find different examples ranging from the simple RecordID (`AlteryxBasePluginsGui.RecordID.RecordID`) which calls onto a C++ based function, through to all the optimisation plugins which use and R based macro behind them, and onto the new Formula tool (`AlteryxBasePluginsGui.Formula.Formula`). There is also and example plugin in this folder (`JavascriptPluginExample`) which has lots of bits and pieces pointing you in the direction you might need to go.

The second location (and the one full of all the goodies) is `bin\RuntimeData\HtmlAssets\Shared\1\lib`. In here you will find all the source for the types used by the SDK. The typings file is an attempt to distill what I found in here into a library. You can also find some of the unit test files within this folder. This gives an awful lot of insight into how to call the API and this guide is based on what I found.

*While you are in here if you look a couple of directories above you will find the Data Breaker Easter Egg. After that all you need to do is work out how to start it within Alteryx!*

![Data Breaker](assets/alteryxJS/dataBreaker.jpg)

Looking around at the plug in widgets in here, it is easy to see they are using React for creating widgets. This is great as it is pretty easy to use these widgets within tools.

In order to make it a little bit easier to work with the SDK within TypeScript, I have stuck together a [type definition file](https://github.com/jdunkerley/AlteryxAddIns/blob/TableauWDC/Alteryx.d.ts) for the SDK as I see it. This is clearly not a first party supported file so while I'll do my best to keep it inline with API and correct mistakes I expect there will be a few issues with it! This is not looking at the widget components only the classes supporting them.



This

## Overview of the SDK


## Structure of a Plug In

## Installation in HTML Run