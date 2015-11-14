# Appodeal iOS SDK
The Appodeal iOS SDK is a mediation network. It
provides the functionality for showing interstitials, banner and video ads.

## Requirements
Appodeal iOS SDK works on >= iOS 7.1 version and is compatible with both ARC and non-ARC projects. It depends (Project Settings -> Build Phases -> Link Binary With Libraries) on the following Apple frameworks:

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
* CoreTelefony
* EventKit
* EventKitUI
* libc++
* libsqlite3.dylib
* libxml2.2.dylib
* libz.dylib
* MediaPlayer
* MessageUI
* MobileCoreServices
* QuartzCore
* Security
* Social
* StoreKit
* SystemConfiguration
* Twitter
* UIKit
* WebKit

You will need the latest developer tools in order to build Appodeal iOS SDK. Old Xcode versions might work, but compatibility will not be explicitly maintained.

## Adding Appodeal iOS SDK to your project

### Static library

You can also add Appodeal iOS SDK as a static library to your project or workspace. 

1. Download the [latest ios sdk version](https://s3-us-west-1.amazonaws.com/appodeal-ios/0.6.0/Appodeal.zip) and extract Appodeal iOS SDK.
2. Open your project in Xcode, then drag and drop **Appodeal.framework** and **Resources** folder onto your project or workspace (use the "Product Navigator view") and choose "Copy items into destination group's folder and click Finish".  

![](http://dl.dropbox.com/s/8z80aridd4gqxub/Screen%20Shot%202015-04-23%20at%204.30.58%20PM.png)

3. Linker Flags: Click Project -> Build Settings -> Search for other linker flags -> Add "-ObjC"

![](http://dl.dropbox.com/s/bqlv32995a4t164/Screen%20Shot%202015-04-23%20at%204.38.45%20PM.png)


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