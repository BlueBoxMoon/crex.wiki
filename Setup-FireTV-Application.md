Start with the Sample.Android project over in the crex-samples repository. From here we will make a few small changes to customize it for your use.

1. Make a copy of the `Sample.Android` directory into your own repository
2. Rename the `Sample.Android.csproj` file to whatever you are going to call this project (example: `Sample Shurch FireTV.csproj`
3. Edit the file you just renamed (the `.csproj` file). Generate a new `ProjectGuid` value (optional but recommended), then update the `RootNamespace` and `AssemblyName` to values that make sense to your organization (example: `com.samplechurch.TVApp`).
4. Edit the `LaunchActivity.cs` file and change the namespace to match the `RootNamespace` from step 3.
5. Edit the `Properties/AndroidManifest.xml` file. If you have an existing application you are replacing, you will need to set the `versionCode` and `versionName` attributes appropriately to be the next version up from your existing app. Next update the `package` attribute to be unique to your organization (example: `com.samplechurch.TVApp`).
6. Edit the `Properties/AssemblyInfo.cs` file. Update the `AssemblyTitle` and `AssemblyProduct` to match your organization (example: `com.samplechurch.TVApp`).
7. Edit the `Resources/values/resources.xml` file. Update the application name to the display name you want visible on the FireTV dashboard (example: `Sample Church` or maybe `Sample Church Live`).
8. Edit the `Assets/config.json` file and make any changes you want, at a minimum you need to update the `ApplicationRootUrl`. You can look at the config documentation (TODO) to see what other options can be set.
9. Replace the two `ic_launcher.png` files in `Resources/mipmap-xhdpi` and `Resources/mipmap-xxxhdpi` with your own app images. These are not currently used, but you should set them up anyway so that they are ready in the future. Also make sure you use the same resolutions of the existing files.