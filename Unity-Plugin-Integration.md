AppodealAds Unity Plugin
==============================

The AppodealAds Unity Plugin helps provides a way to
serve AppodealAds in a Unity project deployed as native Android or iOS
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
    * XCode 5.1 or above
    * [Appodeal-iOS-SDK.zip](http://dl.dropbox.com/s/tandgz79v1t971q/Appodeal-iOS-SDK.zip) | [check Getting Started](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started)
    * 7.0.0 or higher

Downloads
----------
Please check out our [AppodealAdsPlugin.unitypackage](http://dl.dropbox.com/s/zg1no6xfiv42lw8/AppodealAdsPlugin.unitypackage)

Integrate the Plugin into your Game
-----------------------------------

1. Open your project in the Unity editor.
2. Navigate to **Assets -> Import Package -> Custom Package**.
3. Select the AppodealAdsPlugin.unitypackage file.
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

If you're running the **AppodealDemo** sample project, you should be able to run
the project now.

To build and run on iOS, click **File -> Build Settings**, select the iOS
platform, then **Switch Platform**, then **Build**. This will export an
XCode project. You'll need to do the following before you can run it:

1. From the Xcode project navigator, right-click on the project, and choose
Add Files To "<Project Name>".
2. Navigate to and select **AppodealAds folder**.
3. Set **Enable Modules (C and Objective-C)** to **Yes** in
**Build Settings**.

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
