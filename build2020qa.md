# Build 2020 Ask the Experts Question and Answer
(work in progress)

## General Design of WinRT
### Should we move from using WinApi in Desktop application and console application to use WinRT?
I'm assuming that by WinAPI, you're referring to WIn32-style Windows APIs. You should use the APIs that best suit your purpose. E.g. for portable code in C++, you may want to prefer standard library or C runtime functions when available. Although some WinRT-style APIs are an alternate interface and have Win32 counterparts, some features, like notifications, are only available via WinRT APIs. 
			
Windows will continue to focus on primarily (but not exclusively) building new APIs as WinRT style APIs, since that provides a better programming experience and supports more Windows application developers.
			
Although there are exceptions, you can generally use any style of APIs in any style application. Desktop applications can use WinRT functionality, and UWP-style applications can use many Win32 functions.