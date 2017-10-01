# Beyond Alteryx Macros - The Alteryx SDK and API Landscape

![All the languages](assets/alteryxSDKs/sdk-logos.jpg)

I started blogging about the Alteryx SDKs about 15 months ago ([Introduction to the SDK](http://jdunkerley.co.uk/2016/07/29/beyond-alteryx-macros-introduction-to-the-sdk/)) to advertise it existance and show what is possible. At the time I wrote that first post, Alteryx 10.6 was the current version. The HTML/JavaScript SDK had been added in version 10.1 (as announced by [Ned](https://inspiringingenuity.net/2015/12/03/htmlsdk/)).

Having just attend [Inspire Europe 2017](https://www.alteryx.com/inspire-europe-2017-tracks) thought it would be a good time to review what the Alteryx developer landscape looks like today. I heard a lot more people talking about the developer tools and I got to meet some other community memeber using them, as well as giving some demoes to a few people. [Tasha Alfano](https://community.alteryx.com/t5/user/viewprofilepage/user-id/3529) is now the product manager of these tools and she gave a talk on Unlocking the Secret of SDKs and APIs at [London](https://www.youtube.com/watch?v=7zODJHcDq9E).

The idea of this post is to give a quick overview of all the options and some links to resources to get started. As I write or find more resources I will try to keep this post updated.

### General Getting Started Resources

- **Alteryx API & SDK Readme:** `<AlteryxInstallDirectory>/APIs/readme.pdf` contains a quick introduction to APIs and SDKs
- Please note that at least as of v11.5, you no longer need a password to access `AlteryxSDK.zip` file.

## Alteryx's Various SDKs and APIs

![SDK and API Universe](assets/alteryxSDKs/sdk-universe.jpg)

From a developer perspective, there are various places you can hook in and use or extend Alteryx. The APIs and CLI allow you use Alteryx outside of the Designer or Server. The SDKs concentrate on expanding the capabilities of Alteryx.

Alteryx Server has REST APIs allowing for administration and excution of workflows. Two new server products have been added to the Alteryx product line up (Connect and Promote). I can't comment much on these yet but know Promote present REST APIs and expect Connect does as well. For this post I am looking at the capabilities within Designer and the Engine.

## APIs and CLI: Using the Engine Outside Designer

![APIs](assets/alteryxSDKs/engine-apis.jpg)

As before, I still haven't done much with the APIs. You will need either a Designer with Desktop Automation license or a Server license in order to use these. If you don't have either of these you can 'rent' a server within a cloud VM in either [AWS marketplace](https://aws.amazon.com/marketplace/pp/B06XPT15CX) or [Azure marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/alteryx.alteryx-server?tab=PlansAndPrice) to try them out.

The APIs provide a way to easily embedded running an Alteryx Wizard (the original name for Analytic Apps) or Module (workflow) within .Net. What's fun is you can also dynamically generate XML an run it within the engine. You can run the engine either within the same process or within a separate process connected by . Within the C++ SDK there is also an Alteryx Engine API allowing you to do the same in native C++.

The CLI in Alteryx is a command line tool allowing you to run a workflow in the engine. I have been using this alot as part of my unit testing. It is called by running `AlteryxEngineCmd.exe`. The syntax is:

``` none
AlteryxEngineCmd.exe Version 11.5.1.31573 © Alteryx, Inc. - All Rights Reserved.

Usage:
AlteryxEngineCmd MyModule.yxmd

or
AlteryxEngineCmd MyAnalyticApp.yxwz AnalyticAppValues.xml

or
AlteryxEngineCmd AnalyticAppValues.xml
        Runs the Analytic App contained in the <Module>Path</Module> tag of AnalyticAppValues.xml

or
AlteryxEngineCmd /Encrypt Mymodule.yxwz Output.yxwz [CommaSeparatedSerialNumbers [ExpirationDate]]

Returns: 0 - Success, 1 - Warnings Exist, 2 - Errors Exist
```

### API Getting Started Resources

- **Getting Started with the Alteryx APIs:** `<AlteryxInstallDirectory>/APIs/SampleCode/Getting Started with the Alteryx API.pdf`
- **Class Documentation:**
  - *.Net:* `<AlteryxInstallDirectory>/APIs/AlteryxEngineAPI.chm` contains documentation of all the .Net APIs
  - *C++:* `<AlteryxInstallDirectory>/APIs/AlteryxSDK.zip/Documentation/AlteryxSDK.chm` within the Alteryx Engine section
- **.Net Samples**: All within `<AlteryxInstallDirectory>/APIs/SampleCode/`
  - *AlteryxApiSample:* – Sample project to run an Analytic App, pass in parameters, and consume data
- **CLI Syntax help:** Run `AlteryxEngineCmd.exe` in the `<AlteryxInstallDirectory>/bin/` with no parameters to display command syntax

## SDKs: Expanding Alteryx's Tools and Capabilites

The SDKs concentrate on expanding Alteryx's functionality. Specifically in two areas:

- Custom Function for expressions
- Custom Tools

The picture below shows the huge range of choice available to you:

![SDK Choices](assets/alteryxSDKs/alteryx-sdks.jpg)

## Custom Functions

