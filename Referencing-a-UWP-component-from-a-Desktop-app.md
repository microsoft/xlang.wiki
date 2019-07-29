With the introduction of Reg-Free WinRT, VCRT Forwarding, Xaml Islands, and other technologies, developers can now consume UWP components from native desktop applications. 

However, there is a limitation in Visual Studio that prevents adding a project-project reference that would generate the desired component projection headers.  This issue is being investigated:

* [Bug 854753](https://devdiv.visualstudio.com/DevDiv/_workitems/edit/854753): [Feedback] A reference cannot be added because the two projects target different platforms.

In the meantime, a workaround is to add the project reference manually, either to your app's vcxproj or propertysheet.props (if you have one). Here's a walkthrough with an example of an MFC Application referencing a C++/WinRT Windows Runtime component project.

Using Visual Studio 2019, create a new solution with a Desktop MFC Application project:
* File | New | Project | Search for "MFC App" (which is a C++ Windows Desktop application). Select it and click Next. Adjust any desired defaults appropriately (e.g. Create new solution) and click Finish.

Add a C++/Windows Runtime Component project to the solution:
* File | New | Project | Search for "C++/WinRT". Select the "Windows Runtime Component (C++/WinRT)" template and click Next. Adjust any desired defaults appropriately (e.g. Add to solution) and click Create. Set the appropriate minimum and target versions and click OK.

You can now build both projects successfully but the MFC project doesn't yet have a reference to the C++/WinRT component. Let's manually add that reference.

In the MFC App project, create a new file named "Directory.Build.props" directly in the project directory and add it to the project.
* Select the MFC App projection in the solution explorer and: File | New | File... | Web | XML file. Rename the file to "Directory.Build.props" and add the following XML to the file. Adjust the folder name and .vcxproj file as appropriate to match what you named your C++/WinRT Runtime Component project.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project>
  <ItemGroup>
    <ProjectReference Include="..\WindowsRuntimeComponent\WindowsRuntimeComponent.vcxproj" />
  </ItemGroup>
</Project>
```
Build the C++/WinRT runtime component project, if you haven't previously. Now build the MFC App project. In the Solution Explorer, in the MFC App project, under the "References" node, you'll now see a reference to the C++/Windows runtime component project.

You can view the C++/WinRT generated header files by clicking "Show All Files" in the Solution Explorer. Open the Debug folder (or Release if you've done a Release build), Look in Generated Files\winrt and you'll find the C++/WinRT generated header for your Windows Runtime component namespace. For example, if your Windows Runtime Component project is named "MyComponent" then you'll find a header file named MyComponent.h.

TO use the C++/WinRT class in your MFC project, simply add the following include to your pch.h file:

```C++
#include "winrt/MyComponent.h"
```

Next, in order for a Desktop app to locate and load your Windows Runtime component, the Desktop app must be packaged as a UWP application using a Package projection.

Add a Packaging projection to your solution.
* File | New | Project | Search for "Windows Application Packaging". Three such templates are available. Be sure to select the one that says "C++ Windows UWP Desktop". Click Next. Change the default to "add to solution". Click Create and select the minimum and target versions.
* Right-click the Applications node in the Packaging project in the Solution Explorer and select Add Reference...
* Select the MFC application reference and click OK. You don't select the C++/WinRT component as it's already a dependency of the MFC application.

Finally, you must update the Package.appxmanifest file in the Packaging application with the list of the activatable classes in your Windows Runtime Component. The easiest way to do this is to edit the XML directly.
* Right-click on Package.appxmanifest and click View Code.
* Add the appropriate entries as one or more "Extension" elements in an "Extensions" node. Here's an example:

```xml
<?xml version="1.0" encoding="utf-8"?>

<Package
  xmlns="http://schemas.microsoft.com/appx/manifest/foundation/windows10"
  xmlns:uap="http://schemas.microsoft.com/appx/manifest/uap/windows10"
  xmlns:rescap="http://schemas.microsoft.com/appx/manifest/foundation/windows10/restrictedcapabilities"
  IgnorableNamespaces="uap rescap">

  . . .

  <Extensions>
    <Extension Category="windows.activatableClass.inProcessServer">
      <InProcessServer>
        <Path>WindowsRuntimeComponent.dll</Path>
        <ActivatableClass ActivatableClassId="WindowsRuntimeComponent.Class" ThreadingModel="both"/>
      </InProcessServer>
    </Extension>
  </Extensions>
</Package>

```

Now you're all done! Set the startup project to be the Packaging project. Run the application and your MFC application can now load and call methods on your Windows Runtime component.




