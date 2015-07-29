# Appodeal iOS SDK
The Appodeal iOS SDK is a mediation network. It
provides the functionality for showing interstitials, banner and video ads.

Requirements
------------
* Xcode 5.1 or higher
* Deployment target of 7.0 or higher
* [Install CocoaPods](http://guides.cocoapods.org/using/getting-started.html) to simplify dependency management

Adding the SDK to your Xcode project
------------
There are two ways to add the AppodealAds SDK to your Xcode project:
* [Using CocoaPods](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started#using-cocoapods) (Recommended)
* [Manually](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started#manually-using-the-sdk-download), using the SDK download

## Using CocoaPods
>CocoaPods manages library dependencies for your Xcode projects and is the recommended approach for deploying the AppodealAds SDK. If you don't have CocoaPods installed on your machine, see the CocoaPods [installation guide](http://guides.cocoapods.org/using/getting-started.html).

### Create the Podfile

The AppodealAds iOS SDK is available through [Cocoapods](http://cocoapods.org/), a popular dependency management system for Objective-C projects.
To download and incorporate the AppodealAds iOS SDK into your project using Cocoapods, add the following line to your project's podfile:
```objective-c
pod "AppodealMobileAds"

pod "ChartboostSDK",           "~> 5.3.0"
pod "Google-Mobile-Ads-SDK",   "~> 7.3.1"
pod "AdColony",                "~> 2.5.1"
pod "VungleAdvertiserSDK",     "~> 3.0.13"
pod "mopub-ios-sdk",           :podspec => 'https://raw.github.com/appodeal/appodeal-ios-demo/master/Specs/Mopub.podspec'
pod "UnityAds",                :podspec => 'https://raw.github.com/appodeal/appodeal-ios-demo/master/Specs/UnityAds.podspec'
pod "AmazonAds",               :podspec => 'https://raw.github.com/appodeal/appodeal-ios-demo/master/Specs/AmazonAds.podspec'
pod "AerServ",                 :podspec => 'https://raw.github.com/appodeal/appodeal-ios-demo/master/Specs/AerServ.podspec'
```
After running `pod install` (if you’re setting up Cocoapods for the first time) or `pod update` (if you’re adding AppodealAds to an existing Cocoapods project), your project will be ready to use the base AppodealAds iOS SDK.

>Note: To update to the latest SDK, run `pod update` from the terminal, in the same directory as the Podfile. This command automatically pulls in the latest pods and references them in your app.

## AppLovin Integration
Add Your AppLovin SDK Key.

Project Settings -> Info, click on one of the rows of Custom iOS Properties and click the + to add a new row. The key of the new row key should be AppLovinSdkKey and the value: "TA7nlRNu4oiZ7PWQ-ip1L4dWvS3ZNwkw5rhqG3hLrOvypQMo79pTER_7u3hF-PA3EstUvZrlykgm82TGCMlQok"

![](http://dl.dropbox.com/s/rib8pdximcag6r0/Screen%20Shot%202015-04-23%20at%204.40.23%20PM.png)

## Manually, using the SDK download

### Download SDK

1. Download the [latest ios sdk version](https://github.com/appodeal/appodeal-ios-demo/wiki) and extract Appodeal iOS SDK.
2. Open your project in Xcode, then drag and drop `AppodealAds` folder onto your project or workspace (use the "Product Navigator view") and choose "Copy items into destination group's folder and click Finish".  

![](http://dl.dropbox.com/s/8z80aridd4gqxub/Screen%20Shot%202015-04-23%20at%204.30.58%20PM.png)

### Add other frameworks that the SDK requires

Appodeal iOS SDK works on >= iOS 6.0 version and is compatible with both ARC and non-ARC projects. It depends (Project Settings -> Build Phases -> Link Binary With Libraries) on the following Apple frameworks:

* AdSupport
* AVFoundation
* AudioToolbox
* CoreTelefony
* CoreGraphics
* EventKit
* EventKitUI
* MessageUI
* StoreKit
* SystemConfiguration
* CoreLocation
* UIKit
* CoreMedia
* MediaPlayer
* QuartzCore
* CoreImage
* CoreFoundation
* libz.dylib
* Social
* WebKit
* libsqlite3.dylib
* CFNetwork
* libxml2.2.dylib

You will need the latest developer tools in order to build Appodeal iOS SDK. Old Xcode versions might work, but compatibility will not be explicitly maintained.

3. Linker Flags: Click Project -> Build Settings -> Search for other linker flags -> Add "-ObjC"

![](http://dl.dropbox.com/s/bqlv32995a4t164/Screen%20Shot%202015-04-23%20at%204.38.45%20PM.png)

## For Applications that use MRC

If your application uses Manual Reference Counting (MRC) you must tell the compiler to build the MoPub iOS SDK source files with ARC. This has no impact on your application and can be done relatively easily:

First, click on your application's target, then click on Build Phases and expand the Compile Sources group. Now select all the MoPubSDK source files. These will be grouped together near the end if you have recently dragged the SDK in.

Once the files are selected scroll down and double click on the last file. You should see a blank popup appear. Enter `-fobjc-arc` and hit return. This should add the `-fobjc-arc` flag to all the selected files.

## SDK Initialization

Import `<AppodealAds/Appodeal.h>` in `AppDelegate.m` and start sdk initialization with one of these methods:
* `[Appodeal initWithAppId:@"APPODEAL_APP_KEY"]` - initialized banner, interstitial and video
* `[Appodeal initWithAppId:@"APPODEAL_APP_KEY" autoCache:(BOOL)autoCache]`
* `[Appodeal initWithAppId:@"APPODEAL_APP_KEY" adTypes:(AODAppodealAdType)adTypes]`
* `[Appodeal initWithAppId:@"APPODEAL_APP_KEY" adTypes:(AODAppodealAdType)adTypes autoCache:(BOOL)autoCache]`

in `didFinishLaunchingWithOptions` method
>adTypes set Ad types (ex. INTERSTITIAL, VIDEO, BANNER)
    ALL and ANY - combination of all currently supported and future ad types
    Ad types can be combined using "|" operator. For example INTERSTITIAL | VIDEO



```objective-c
#import "AppDelegate.h"
#import <AppodealAds/Appodeal.h>

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    // Appodeal SDK Initialization
    [Appodeal initWithAppId:@"APPODEAL_APP_KEY"];
    return YES;
}

@end
```