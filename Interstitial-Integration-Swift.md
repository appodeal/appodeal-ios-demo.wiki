# Interstitial Integration for Swift
Interstitial ads provide full-screen experiences, commonly incorporating rich media to offer a higher level of interactivity than banner ads.
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating interstitial ads in your app, you’ll need to go through the steps in our [Getting Started Guide Swift](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started-Swift) to create an account on Appodeal and integrate the SDK into your project.

## Basic integration

```swift
import UIKit

class ViewController: UIViewController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        Appodeal.show(self, adType: AODAppodealAdType.INTERSTITIAL)
    }
    
}
```

## Delegate callbacks (optional)

`AODInterstitialDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an interstitial has successfully loaded, or when an interstitial is about to appear.
To handle callbacks you need implement `AODInterstitialDelegate` protocol.

```swift
import UIKit

class ViewController: UIViewController, AODInterstitialDelegate {
    override func viewDidLoad() {
        super.viewDidLoad()
        Appodeal.setInterstitialDelegate(self);
    }
    
    //MARK: - AODInterstitialDelegate
    
    func onInterstitialAdLoaded(adName: String!, isPrecache: Bool) {
        NSLog("interstitial from %@ did load", adName);
    }
    
    func onInterstitialAdFailedToLoad(adName: String!) {
        NSLog("interstitial from %@ failed to load", adName);
    }
    
    func onInterstitialAdShown(adName: String!) {
        NSLog("interstitial from %@ failed to load", adName);
    }
    
    func onInterstitialAdClicked(adName: String!) {
        NSLog("interstitial from %@ has been clicked", adName);
    }
    
    func onInterstitialAdClosed(adName: String!) {
        NSLog("interstitial from %@ has been closed or dismissed", adName);
    }
}
```
 
## Testing mode (optional)

```swift
import UIKit

class ViewController: UIViewController, AODInterstitialDelegate {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // set testing mode
        Appodeal.setTesting(true); // Note: Disable before publish on App Store.
        
        // show full screen banner
        Appodeal.show(self, INTERSTITIAL);
    }
    
}
```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).