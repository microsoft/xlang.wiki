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