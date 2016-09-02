# Appodeal iOS SDK
![](https://img.shields.io/badge/version-v0.10.10-brightgreen.svg) [![](https://img.shields.io/badge/download-here-red.svg)](https://bit.ly/appodeal-ios-sdk-0-10-10)  
The Appodeal iOS SDK is a mediation network. It
provides the functionality for showing interstitials, banner and video ads.

Requirements
------------
* Xcode 7.3  
* Deployment target of 8.0 or higher
* [Install CocoaPods](http://guides.cocoapods.org/using/getting-started.html) to simplify dependency management

Adding the SDK to your Xcode project
------------
There are two ways to add the Appodeal SDK to your Xcode project:
* [Using CocoaPods](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started#using-cocoapods) (Recommended).    
* [Manually](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started#manually-using-the-sdk-download), using the SDK download

## Using CocoaPods
>CocoaPods manages library dependencies for your Xcode projects and is the recommended approach for deploying the Appodeal SDK. If you don't have CocoaPods installed on your machine, see the CocoaPods [installation guide](http://guides.cocoapods.org/using/getting-started.html).

### Create the Podfile

The Appodeal iOS SDK is available through [Cocoapods](http://cocoapods.org/), a popular dependency management system for Objective-C projects.
To download and incorporate the Appodeal iOS SDK into your project using Cocoapods, add the following line to your project's Podfile:
```objective-c
platform :ios, '8.0'   

source 'https://github.com/appodeal/CocoaPods.git'
source 'https://github.com/CocoaPods/Specs.git'

pod 'Appodeal', '~> 0.10'

target 'Your App Build Target Name' do

end
```
Use [github help] (https://help.github.com/articles/generating-ssh-keys/) to add ssh key   
After running `pod install` (if you’re setting up Cocoapods for the first time) or `pod update` (if you’re adding Appodeal to an existing Cocoapods project), your project will be ready to use the base Appodeal iOS SDK.

>Note: To update to the latest SDK, run `pod update` from the terminal, in the same directory as the Podfile. This command automatically pulls in the latest pods and references them in your app.

## Manually, using the SDK download

### Download SDK

1. Download the [latest iOS SDK version](https://bit.ly/appodeal-ios-sdk-0-10-9) and extract Appodeal iOS SDK.
2. Open your project in Xcode, then drag and drop **Appodeal.framework** and **Resources** folder onto your project or workspace (use the "Product Navigator view") and choose "Copy items into destination group's folder and click Finish".  

![](http://dl.dropbox.com/s/8z80aridd4gqxub/Screen%20Shot%202015-04-23%20at%204.30.58%20PM.png)

### Add other frameworks that the SDK requires

Appodeal iOS SDK works on >= iOS 8.0 version and is compatible with both ARC and non-ARC projects. It depends (Project Settings -> Build Phases -> Link Binary With Libraries) on the following Apple frameworks:

* AdSupport
* AudioToolbox
* AVFoundation
* CFNetwork
* CoreFoundation
* CoreGraphics
* CoreImage
* CoreLocation
* CoreMedia
* CoreMotion
* CoreTelephony
* EventKit
* EventKitUI
* JavaScriptCore
* libc++
* libsqlite3.dylib
* libxml2.2.dylib
* libz.dylib
* MediaPlayer
* MessageUI
* MobileCoreServices
* QuartzCore
* SafariServices   
* Security
* Social
* StoreKit
* SystemConfiguration
* Twitter
* UIKit
* WebKit
* CoreBluetooth
* GLKit

You will need the latest developer tools in order to build Appodeal iOS SDK. Old Xcode versions might work, but compatibility will not be explicitly maintained.

3. Linker Flags: Click Project -> Build Settings -> Search for other linker flags -> Add "-ObjC"

![](http://dl.dropbox.com/s/bqlv32995a4t164/Screen%20Shot%202015-04-23%20at%204.38.45%20PM.png)

## For Applications that use MRC

If your application uses Manual Reference Counting (MRC) you must tell the compiler to build the MoPub iOS SDK source files with ARC. This has no impact on your application and can be done relatively easily:

First, click on your application's target, then click on Build Phases and expand the Compile Sources group. Now select all the MoPubSDK source files. These will be grouped together near the end if you have recently dragged the SDK in.

Once the files are selected scroll down and double click on the last file. You should see a blank popup appear. Enter `-fobjc-arc` and hit return. This should add the `-fobjc-arc` flag to all the selected files.


## SDK Initialization

In `AppDelegate.swift` start sdk initialization with one of these methods:
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY")` - initialized banner, interstitial and video
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", autocache: (BOOL)autocache)`
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", types: (AppodealAdType)types)`
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", types: (AppodealAdType)types, autocache: (BOOL)autocache)`

in `didFinishLaunchingWithOptions` method
>types set Ad types (ex. `AppodealAdType.Interstitial`, `AppodealAdType.Video`, `AppodealAdType.Banner`, `AppodealAdType.NativeAd`)  
    ALL and ANY - combination of all currently supported and future ad types
    To combine Ad types use following example: `let adTypes: AppodealAdType = [.Interstitial, .Banner];           Appodeal.initializeWithApiKey("YOUR_API_KEY", types: adTypes)`



```swift

import UIKit
import Appodeal

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?

    func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
        Appodeal.initializeWithApiKey("APPODEAL_APP_KEY")
        return true
    }

}

@end
```