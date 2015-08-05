# Appodeal iOS SDK
The Appodeal iOS SDK is a mediation network. It
provides the functionality for showing interstitials, banner and video ads.

## Requirements
Appodeal iOS SDK works on >= iOS 7.0 version and is compatible with both ARC and non-ARC projects. It depends (Project Settings -> Build Phases -> Link Binary With Libraries) on the following Apple frameworks:

* AdSupport
* AVFoundation
* AudioToolbox
* CoreTelephony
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
* libc++
* WebKit
* libsqlite3.dylib
* CFNetwork
* libxml2.2.dylib

You will need the latest developer tools in order to build Appodeal iOS SDK. Old Xcode versions might work, but compatibility will not be explicitly maintained.

## Adding Appodeal iOS SDK to your project

### Static library

You can also add Appodeal iOS SDK as a static library to your project or workspace. 

1. Download the [latest ios sdk version](https://s3-us-west-1.amazonaws.com/appodeal-ios/0.4.2/Appodeal.zip) and extract Appodeal iOS SDK.
2. Open your project in Xcode, then drag and drop Appodeal.framework and Resources folder onto your project or workspace (use the "Product Navigator view") and choose "Copy items into destination group's folder and click Finish".  

![](http://dl.dropbox.com/s/8z80aridd4gqxub/Screen%20Shot%202015-04-23%20at%204.30.58%20PM.png)

3. Linker Flags: Click Project -> Build Settings -> Search for other linker flags -> Add "-ObjC"

![](http://dl.dropbox.com/s/bqlv32995a4t164/Screen%20Shot%202015-04-23%20at%204.38.45%20PM.png)

4. Сreate a Swift Bridging Header

   Add a new file to Xcode (File > New > File), then select “Source” and click “Header File“.

   Name your file “YourProjectName-Bridging-Header.h”.

   Create the file.

   Navigate to your project build settings and find the “Swift Compiler – Code Generation” section.  You may find it faster to type in “Swift Compiler” into the search box to narrow down the results.  Note: If you don’t have a “Swift Compiler – Code Generation” section, this means you probably don’t have any Swift classes added to your project yet.  Add a Swift file, then try again.

   Next to “Objective-C Bridging Header” you will need to add the name/path of your header file.  If your file resides in your project’s root folder simply put the name of the header file there.  Examples:  “ProjectName/ProjectName-Bridging-Header.h” or simply “ProjectName-Bridging-Header.h”.

  Open up your newly created bridging header and add the following line:

\#import \<Appodeal/Appodeal.h>

## SDK Initialization

In `AppDelegate.swift` start sdk initialization with one of these methods:
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY")` - initialized banner, interstitial and video
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", autocache: (BOOL)autocache)`
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", types: (AppodealAdType)types)`
* `Appodeal.initializeWithApiKey("APPODEAL_APP_KEY", types: (AppodealAdType)types, autocache: (BOOL)autocache)`

in `didFinishLaunchingWithOptions` method
>types set Ad types (ex. `AppodealAdTypeInterstitial`, `AppodealAdTypeVideo`, `AppodealAdTypeBanner`)
    ALL and ANY - combination of all currently supported and future ad types
    Ad types can be combined using "|" operator. For example `AppodealAdTypeInterstitial | AppodealAdTypeVideo`



```swift

import UIKit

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