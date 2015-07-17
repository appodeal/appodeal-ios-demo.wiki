# Video Integration for iOS
Video ads provide full-screen experiences, commonly incorporating rich media to offer a higher level of interactivity than banner and interstitial ads.
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating video ads in your app, you’ll need to go through the steps in our [Getting Started Guide Swift](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started-Swift) to create an account on Appodeal and integrate the SDK into your project.

## Basic integration

```swift
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // show full screen banner
        Appodeal.show(self, adType: AODAppodealAdType.VIDEO) // Note: You need to pass active View Controller as parameter.
    }
    
}
```

## Delegate callbacks (optional)

`AODVideoAdDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an video ad has successfully loaded, or when an video ad did complete then you can reward user virtual currency.
To handle callbacks you need implement `AODVideoAdDelegate` protocol.

```swift
import UIKit

class ViewController: UIViewController, AODVideoAdDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()
        // set delegate
        Appodeal.setVideoAdDelegate(self);
    }
    
    //MARK: - AODVideoAdDelegate
    
    func onVideoAdDidLoad(adName: String!) {
        NSLog("video ad from %@ did load", adName);
    }
    
    func onVideoAdDidFailToLoad(adName: String!) {
        NSLog("video ad from %@ failed to load", adName);
    }
    
    func onVideoAdDidAppear(adName: String!) {
        NSLog("video ad from %@ failed to load", adName);
    }
    
    func onVideoAdDidReceiveTapEvent(adName: String!) {
        NSLog("video ad from %@ has been clicked", adName);
    }
    
    func onVideoAdDidDisappear(adName: String!) {
        NSLog("video ad from %@ has been closed or dismissed", adName);
    }
    
    func onVideoAdShouldRewardUser(adName: String!, reward amount: Int32) {
        NSLog("video ad from %@ has been completed and user rewarded %d virtual currency", adName, amount);
        
    }
}
```
 
## Testing mode (optional)

```swift
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // set testing mode
        Appodeal.setTesting(true); // Note: Disable before publish on App Store.
        
        // show full screen banner
        Appodeal.show(self, VIDEO);
    }
}
```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).