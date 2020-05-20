# Build 2020 Ask the Experts Question and Answer
(work in progress)

## General Design of WinRT
### Should we move from using WinApi in Desktop application and console application to use WinRT?
I'm assuming that by WinAPI, you're referring to WIn32-style Windows APIs. You should use the APIs that best suit your purpose. E.g. for portable code in C++, you may want to prefer standard library or C runtime functions when available. Although some WinRT-style APIs are an alternate interface and have Win32 counterparts, some features, like notifications, are only available via WinRT APIs. 
			
Windows will continue to focus on primarily (but not exclusively) building new APIs as WinRT style APIs, since that provides a better programming experience and supports more Windows application developers.
			
Although there are exceptions, you can generally use any style of APIs in any style application. Desktop applications can use WinRT functionality, and UWP-style applications can use many Win32 functions.

### Where is a good place to understand the Windows Runtime?
We recognize that there's a lack of good content. There's no Windows Runtime equivalent to the Don Box "Essential COM" book. Even the [Wikipedia page](https://en.wikipedia.org/wiki/Windows_Runtime) could use a little work, but it's not a bad place to start. The Microsoft [documentation](https://docs.microsoft.com/en-us/windows/uwp/winrt-components/) also has some background that can be useful. We're looking into how to supplement what's out there though.

### Were there any WinRT features/calls/conventions that were particularly difficult to represent in each of the languages?
We addressed this a little in the talk. Every language presents unique challenges and opportunities. Coroutines are a common sticking point. Support in each language is a little different, and C++ support is so new that we've had to work with the Microsoft compiler team & contributors to the ISO C++ committee to really get it right. Events and properties map very nicely into some languages, but require a bit of masssaging to get right in others. For example C++ doesn't have a notion of a property getter / setter, so we had to choose a model that felt reasonable to a C++ developer, and that involved some debate.

### Were there any early engineering decisions that you regret? Something that you would've done differently knowing what you know now?
The single most painful decision was around versioning of interfaces. We maintain binary stability across versions in Windows interfaces so that applications keep working. Early in the design process for the Windows Runtime we considered using COM-style interface inheritance. However, we had various extensibility models, and ultimately decided we didn't want to use this mechanism too early in the process, so that it would be available as an escape hatch later to solve problems that, perhaps, we hadn't anticipated. So instead, every new version of an interface was a distinct interface, with it's own vtable (that contained only the new methods).

Now, looking back, it's clear that we didn't need to keep that escape hatch, and that we've paid a significant performance penalty since it meant that object instances grew by a pointer with each version that introduced new methods (as well as other associated costs). that has added up over time. We've begun to address the problem by introducing the concept of "fastabi". Unfortunately, to realize the full benefit, we need projections to support it as well. C++ /WinRT has full support, and cswinrt should have support soon. It'll allow us to significantly collapse v-tables significantly, while using some dynamic behavior to maintain binary compatibility when needed. It also significantly reduces the overhead of working with non-sealed types like XAML objects. 

It's taking a lot of work to retrofit this functionality, but the performance benefits are significant. When we get closer to rolling out support in Windows implementations, we'll write a bit more about how it works as well. Otherwise, the implementation is there in C++ /WinRT to see, but the details of the design are non-trivial to work out.

### I'm concerned that using the Windows Run Time will eventually force me to only use the Windows App Store to distribute my software. Are there any safeguards against such a possible scenario in your development roadmap?
The Windows Runtime does not impose such a restriction. They're just a type of Windows API, and can be used by any application. There are differences in support for registration of your own WinRT types between UWP & desktop applications. However, this is phasing out. You can use [reg-free winrt](https://blogs.windows.com/windowsdeveloper/2019/04/30/enhancing-non-packaged-desktop-apps-using-windows-runtime-components/) to use winrt types from desktop applications. There's also an open source library that will allow you to leverage the same support on earlier versions of Windows using the same manifest schema.

### In my experience, many (most?) Windows developers still think that WinRT is tied to the UWP app model - they haven't really paid attention since Windows 8. What's the best way (educational materials, documentation) to get those devs up to speed?
You can point them at this comment? THE WINRT API MODEL IS INDEPENDENT OF UWP.

More seriously though, an unambiguous statement of support is the [DualAPIPartition attribute](https://docs.microsoft.com/en-us/uwp/api/Windows.Foundation.Metadata.DualApiPartitionAttribute?view=winrt-18362). It indicates which APIs are available for UWP and desktop applications.

### Are you planning to backport WinRT components support for WIn32 desktop apps to earlier versions of Windows 10/8.1? If yes, how?
You can use [reg-free winrt](https://blogs.windows.com/windowsdeveloper/2019/04/30/enhancing-non-packaged-desktop-apps-using-windows-runtime-components/) to use winrt types from desktop applications. The story will continue to improve for this over time, but you can already write a single winrt component that will run on older versions of Win10, and perhaps 8.1, though more caution is required since there are bigger gaps in support for WinRT APIs from desktop apps. Many APIs that work in desktop apps in Windows 10 would have had issues in that scenario on Windows 8 due to dependencies on application identity & registration data. There has been a concerted effort to improve this.

### What is the status of xlang (cross platform WinRT support).
Plans change sometimes, and that's what happened to xlang. There were some non-public projects internal to Microsoft that had similar interests, but that interest dried up or was delayed, so we've temporarily parked the cross-language aspect of the project. The repo contains both Windows and cross-platform infrastructure, though, and if you look at the history, you'll see that we're continuing to improve & maintain the Windows aspects of the project.

We're excited about the possibilities of cross-platform support as well, and hope we'll be able to get back to that aspect of the work in the future.

### When should developers consider WinRT projections over the API directly?
Some WinRT APIs are wrappers over existing functionality. Others are truly unique APIs that do not have a Win32 or COM equivalent. Often, when there is a Win32 equivalent, the WinRT APIs are tuned to provide better quality support for the appcontainer or UWP environments, so if that's a consideration, it's worth paying attention to the details. Of course, if you're writing code in a language other than C or C++, it may just be easier to use the WinRT API than the alternative.

### How does DirectX fit into the picture?
This could be one of two questions: "Is DirectX going to offer a WinRT API?", and "Is DirectX going to support UWP applications?". These are two independent variables. 

DirectX uses a COM-like or nano-COM API model. It looks like COM at a glance, but doesn't strictly adhere to COM rules. The allows DirectX to make some very low-level optimizations that would not be possible in a strict COM API, and by extension, in a WinRT API.

DirectX APIs can be use to build UWP-style applications. You can see samples of that [here](https://docs.microsoft.com/en-us/windows/uwp/gaming/directx-samples).

### Are there plans to improve IO and Windows.Storage APIs such as improving UX for broadFileSystemAccess or asking the user if the app can access a folder without the user choosing it first.
We've heard this messaging load and clear from our community. See https://github.com/microsoft/ProjectReunion/issues/8.

### Is there a plan to support [my favorite win32 APIs] in WinRT?
There's no plan to port all existing libraries or APIs to WinRT. In general, we don't want to build out competing APIs to common library APIs for the various languages unless there's a reason to differentiate. We haven't always followed this model, but this is the current thinking. That said, the experience of programming for Windows in each supported language should be sufficiently complete to build valuable, useful apps, and we recognize that there are still some gaps.

### Have you considered open sourcing a language projection so that the language community could contribute?
We're continuing to move more and more of our tooling into the open source realm. For historical reasons, some tools (like midlrt) are harder to make open-source, though we hope to eventually get there with everything.

* https://aka.ms/cswinrt 
* https://aka.ms/cppwinrt 
* https://aka.ms/rust

### What other languages are you considering?
Generally speaking, we want to meet our developers where they're at and help them build great applications that can light up on Windows with immersive, productive, engaging experiences. That means we need to make it easy to use the platform APIs in the languages and tools that they're using today. By developer count and app install, our top languages are clearly C++ and C#. However, Rust is gaining popularity and has appeal hence the [Rust WinRT](https://github.com/microsoft/winrt-rs) project. 

JavaScript support is complicated by the diversity of runtimes. There's no easy way to write a single JavaScript projection that would support all JS runtimes. We are continuing to evaluate support for a JavaScript projection for one ore more runtimes.

There are, of course, many other programming languages as well, and it's great to see the community interest in producing projections for different languages, such as the [node projection for WinRT](https://github.com/NodeRT/NodeRT), which our team has not been involved in.

### What are the benefits of the WinRT app model in 2020 when one could simply code a cross-platform .NET app? What use cases are appropriate for using Rust/WinRT, etc?
WinRT APIs provide access to unique platform behavior and experiences. Although there's some overlap between the .NET libraries and WinRT APIs, WinRT is not intended to compete with or replace the .NET libraries. Regardless of your choice of language, if you want to differentiate on Windows and leverage the platform to its fullest, there are likely some things that you won't be able to achieve writing strictly portable code.

### Are C++/WinRT or Rust/WinRT good options to build full GUI apps, or is better to build GUI with C# and XAML and use C++/Rust to build non UI components?
Eventually we expect C++ and Rust to be on par with C# but today the Xaml compiler provides superior support for C#. There are some situations where C++ offers some capabilities that are difficult or impossible to achieve in C#. For instance, binary stability of APIs across versions is easier to manage in C++ with IDL-based component definitions. Rust is still in active development, and if you were to try to build UI with it in it's current state (as of 5/20/2020) you would likely find many feature gaps.

## Rust (non-winrt related)
### C++ memory safety has been greatly improved with smart pointers in C++ 11 and beyond. Is Rust memory safety more suitable to systems programming than modern C++ and smart pointers?
The C++ safety features are based on conventions. You have to follow the conventions even in modern C++, otherwise your code is unsafe. The C++ safety features are baked into the language design and enforced at compile time. Having said that, there are many factors that go into choosing a programming language for systems programming or any other scenario. There's no one right answer to this question.

### Which versions of Windows do you foresee being a good fit for Rust (e.g., client, server, core system, embedded)?
All of the SKUs listed should be a reasonable platform to develop for using Rust, though it's up to the Rust maintainers as to which SKUs they want to actively test for and support.
		
### Hi! I have question about tooling for Rust/WinRT. Will be available any tools for Visual Studio 2019? Will it work with msbuild solution system?
At this time we're not aware of plans for msbuild support.

### What was the learning curve for developers on the team moving to Rust? How was the adoption of the new language in the team which was working on a "legacy" code in a different language?
Rust has a steep learning curve. In addition to syntax differences, the memory model for Rust is different enough that it steers you towards different design patterns. You may find that it's sometimes difficult to translate a great C++ component design 1:1 from C++ to Rust just by changing syntax. Even if you succeed, you find that the result is less pleasing in Rust.

### What about Tooling on Windows for Rust (e.g. debuggers, profilers etc.)?
As developers, we always want one more feature or tweak to our toolchain. Rust tools are less evolved than some of the C++ counterparts, but in their current state are generally sufficient to develop interesting & complex code.

### What other projects within Microsoft use Rust?
There's no catalog and we don't have full visibility into all projects happening across the company. However, there are uses within Microsoft in production code. Rust is still very young as programming languages go, so most teams that are interested are still approaching Rust cautiously and carefully assessing how suitable it is for their needs.

## Rust (winrt-related)
### Is there any part of the WinRT written in Rust? If not, do you plan to use it in the future?
Not at this time. We are continuing to actively assess Rust to deliver WinRT components, but have not committed to doing so yet.

### Are there any plans to create an official rust library for non-winrt native win API methods? Is there a plans to expose Rust outside WinRT?
There is definitely a need for some sort of solution in this space. We're actively exploring different options to fill this gap.

### Can Rust directly and seamless consume Win32 C APIs? This has not always been easy with C#.
Our experience so far has been that's it's pretty simple to do so.

### Hi! I have question about tooling for Rust/WinRT. Will be available any tools for Visual Studio 2019? Will it work with msbuild solution system?
We're currently leveraging VSCode. We're not aware of any specific Visual Studio plans to support Rust.

### Can you call Rust Code from C#? Is there any plans to support something like that?
Through WinRT you would be able to make calls in both directions. There are some special considerations involved in activating WinRT components written in C# from other languages. Support for this scenario has not yet been implemented for .NET 5.0, and does not exist in .NET 3.1, though there are ways to work around these limitations.

### Rust lacks stable ABI at this time. WinRT is basically an ABI. What are your plans on Xlang and making it cross-platform? It could help a lot to have a stable ABI in Rust.
See: https://github.com/microsoft/winrt-rs/issues/143

### What's the relation between WinUI and WinRT?, will I be able to build WinUI apps with Rust?
WinUI is built with WinRT and can be used from Rust.
		
### Any doc/tutorial suggestions for migrating legacy MFC C++ app w/WPF + C# + C++/CLI layer, to switch out C# layers with (did I clip something? … ) What was the name of the MS project Ryan mentioned that uses rust extensively and has stuff on github? Couldn't make it out the first time. Thanks.

### Is Rust/WinRT feature complete or still in development?
See https://github.com/microsoft/winrt-rs/

### What is the status of Rust/WinRT? It this an "official" commitment of Microsoft towards the Rust programming language? Or is it more experimental/prototype
This is a project in active development, as is always the case, Microsoft responds to trends in the marketplace, and may adjust priorities at any time. With that said, it's our full intention at this time to support a complete Rust projection, including support for UI development and type authoring.
	
### Is there performance difference when using Rust to call WinRT API compared by C#?
Rust and C++ have comparable performance and tend to be marginally faster than calling WinRT APIs from C#. These are implementation details though, and are subject to change as the languages evolve. The parameter types involved in a call can also change the relative performance in different languages, since projections support different type mappings that may have different overhead.

### What is the roadmap in WinRT regarding Rust and C++? Is Rust preferable to C++ nowadays? Do you replace components written in C++ with Rust? Are there components that must stay in C++ forever?
We have no plans to deprecate C++ support. Both the Windows product team and our customers rely heavily on C++ /WinRT. We hope to see similar adoption of our Rust WinRT support. Neither is a replacement for the other though.

## C++ WinRT
### Do you have plans for improved build performance? Especially when using multiple projects with XAML UI and C++.
C++ modules (when they arrive) will significantly help with this issue. We're looking forward to when we can light up this functionality.

### Does C++/WinRT have same issues for not include headers in SDK as what was with C++/CX and do other languages have these issues?
I'm not entirely certain which issues are being referred to here. That said, C++ /WinRT has no dependencies on the Windows SDK (aside from the metadata). This is an important step in being able to light up module support since modules don't export C++ macro definitions, which the SDK relies heavily on. C++ /WinRT carefully avoids collisions with SDK types and definitions so that the two coexist. I'm not aware of any issues related to this design.

## .NET & WinRT
### Hi, this is a well known question to the group. From .NET dev point of view WinRT has been a let down, given the amount of Windows APIs kept as bare bones COM instead of being upgraded into Windows Runtime Components. Which forces us to use C++/CX to write wrappers ourselves, which only got worse with C++/WinRT lack of proper tooling. When can we expect to finally have all COM based APIs, specially DirectX, finally available as WinRT components to avoid such productivity loss?
There's no practical way to just wrap all Win32 and COM APIs with Windows Runtime equivalents. However, we're aware of the pain points this causes and are actively exploring solutions. Rust developers face a similar issue.

### We tried to integrate C# into our C++ application in the past, but found (in-memory) data sharing awkward - requiring COM or IPC constructs. Does Project Reunion make integration between native and .net easier?
Most project reunion APIs will be WinRT style APIs and be callable directly from C#. Interoperability will be based on the C# winrt projection, which means that you won't need to deal with C#'s interop support directly.
	
### The current version of C# support for WinRT (built into .NET Framework) is plagues with memory issues. For example, I've struggled with GC not being able to resolve circular dependencies because of reference counting. How's the situation with C#/WinRT?
The situation isn't fundamentally different. WinRT APIs are not garbage collected, they are reference counted much like COM objects. As a result careful use of weak references is required to avoid cycles in more complex object graphs.

### How does C#/WinRT relate to the Microsoft.Windows.SDK.Contracts nuget packages? https://www.nuget.org/packages/Microsoft.Windows.SDK.Contracts
C#/WinRT is the new C# language projection, which uses generated code and does not consume the metadata at runtime. The Contracts package contains the winmds needed by .NET desktop apps to reference WinRT components. .NET Framework does read the metadata directly at runtime.

## Project Reunion
### How does Project Reunion changes the trajectory around WinRT, Rust, C++, etc
Project reunion is another customer of the Windows Runtime technology (yay!). There are only a handful of approaches to building binary-stable APIs that can be consumed by different tools. For Windows, we almost exclusively use Win32, COM, and WinRT. Most project reunion APIs will likely be WinRT-style APIs, and WinUI is a great example of this.