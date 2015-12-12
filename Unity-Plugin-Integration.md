Appodeal Unity Plugin
==============================

The Appodeal Unity Plugin helps provides a way to
serve Appodeal in a Unity project deployed as native Android or iOS
applications. Plugin features include:

* Mock ad calls when running inside Unity editor
* Support for Banner Ads
* Support for Interstitial Ads
* Support for Video Ads
* Banner ad events listeners
* A sample project to demonstrate plugin integration

The plugin contains a .unitypackage file for those that want to easily import
the plugin, as well as the source code for those that want to iterate on it.

Requirements
------------
* Unity 4.5
* An appKey

* To deploy on Android:
    * Android SDK 3.2 or higher
    * 4.0 or higher
* To deploy on iOS:
    * Xcode 6.4 (iOS SDK 0.4.8 - deprecated). XCODE 7 (iOS SDK 0.6.0 and upper)
    * Deployment target of 7.1 or higher
    
Downloads
----------
Please check out our [Appodeal Unity Plugin](https://s3-us-west-1.amazonaws.com/appodeal-crossplatform/appodeal-unity/1.13.1_0.4.9/Appodeal.unitypackage)

Integrate the Plugin into your Game
-----------------------------------

1. Open your project in the Unity editor.
2. Navigate to **Assets -> Import Package -> Custom Package**.
3. Select the [Appodeal.unitypackage file] (https://s3-us-west-1.amazonaws.com/appodeal-crossplatform/appodeal-unity/1.13.1_0.4.9/Appodeal.unitypackage).   
4. Import all of the files for the plugins by selecting **Import**. Make sure
to check for any conflicts with files.

Android Setup
-------------

[For users running a version of Unity earlier than 5.0] Navigate to Temp/StagingArea
of your project directory and copy AndroidManifest.xml to Assets/Plugins/Android.
Add the following &lt;meta-data&gt; tag to the AndroidManifest.xml file:

        <activity android:name="com.unity3d.player.UnityPlayerActivity" ...>
        ...
        <meta-data android:name="unityplayer.ForwardNativeEventsToDalvik" android:value="true" />
        </activity>

iOS Setup
---------

No pre-build setup required.

Run the project
---------------

1. To build and run on iOS, click **File -> Build Settings**, select the iOS
platform, then **Switch Platform**, then **Build**. This will generate an
Xcode project.
1. Open `Unity-iPhone.xcodeproj`.
1. Add latest Appodeal iOS Framework to project using [manual integration method](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started#manually-using-the-sdk-download).

If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).

Appodeal Ads Unity API
===========================

The remainder of this guide assumes you are now attempting to write your own
code to integrate Appodeal Ads into your game.

Appodeal Ads Initialization 
-----------------
Here is the minimal code needed to initialize Appodeal Ads.
```c#
using AppodealAds.Unity.Api;
...
string appKey = "YOUR_APPKEY";
Appodeal.initialize (appKey);
```

Basic Banner Flow
-----------------
Here is the minimal code needed to create a banner.
```c#
using AppodealAds.Unity.Api;
...
// Show banner.
Appodeal.show(Appodeal.BANNER);
```

Basic Interstitial Flow
-----------------------
Here is the minimal banner code to create an interstitial.

```c#
using AppodealAds.Unity.Api;
...
// show Interstitial Ad.
Appodeal.show(Appodeal.INTERSTITIAL);

Unlike banners, interstitials need to be explicitly shown. At an appropriate
stopping point in your app, check that the interstitail is ready before
showing it:

if (Appodeal.isLoaded(Appodeal.INTERSTITIAL)) {
    Appodeal.show(Appodeal.INTERSTITIAL);
}
```

Basic Video Flow
-----------------------
Here is the minimal code to create an video ad.

```c#
using AppodealAds.Unity.Api;
...
// Show Video Ad.
Appodeal.show(Appodeal.VIDEO);

Unlike banners, video need to be explicitly shown. At an appropriate
stopping point in your app, check that the video is ready before
showing it:

if (Appodeal.isLoaded(Appodeal.VIDEO)) {
    Appodeal.show(Appodeal.VIDEO);
}
```


Banner Placement Locations
--------------------------
The following constants list the available ad positions:

```c#
Appodeal.BANNER_BOTTOM
Appodeal.BANNER_TOP
Appodeal.BANNER_CENTE
```

Callbacks (optional)
--------------------------

`IInterstitialAdListener`, `IBannerAdListener` and `IVideoAdListener` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an interstitial has successfully loaded, or when an interstitial is about to appear.
To handle callbacks you need implement these interfaces.


Documentation Appodeal iOS SDK
--------------
Check out our [documentation](https://github.com/appodeal/appodeal-ios-demo/wiki) for documentation on using the SDK

Suggesting improvements
------------------------
To file bugs, make feature requests, or to suggest other improvements, please use [github's issue tracker](https://github.com/appodeal/appodeal-unity-plugin/issues).

## For setting xcode export postbuild you need:

1. Download latest Appodeal native ios sdk

2. Set variables in `Editor/AppodealPostProcess.cs`
    ```
    ...
    // !TODO: set this to your xcode project name
    string xcodeProjName = "IOS";
    // !TODO: set this to path, where you download native Appodeal ios sdk
    string appodealSdkPath = "/../Appodeal";
    ...
    ```

3. Run build command
