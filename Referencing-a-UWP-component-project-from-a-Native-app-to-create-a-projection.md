With the introduction of Reg-Free WinRT, VCRT Forwarding, Xaml Islands, and other technologies, developers can now consume UWP components from native desktop applications. 

However, there is a limitation in Visual Studio that prevents adding a project-project reference that would generate the desired component projection headers.  This issue is being investigated:

    [Bug 854753](https://devdiv.visualstudio.com/DevDiv/_workitems/edit/854753): [Feedback] A reference cannot be added because the two projects target different platforms.

In the meantime, a workaround is to add the project reference manually, either to your app's vcxproj or propertysheet.props (if you have one):

    <ItemGroup>
        <ProjectReference Include="..\MyComponent\MyComponent.vcxproj" />
    </ItemGroup>

You can then confirm whether that reference has resolved to the target component winmd, by setting the CppWinRTVerbosity project property to 'high' and rebuilding.  You should see something like:

    1>CppWinRTDynamicWinMDReferences: ..\MyComponent.winmd
