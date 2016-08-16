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
        Appodeal.showAd(AppodealShowStyle.Interstitial, rootViewController: self)
    }
    
}
```

## Delegate callbacks (optional)

`AppodealInterstitialDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an interstitial has successfully loaded, or when an interstitial is about to appear.
To handle callbacks you need implement `AppodealInterstitialDelegate` protocol.

```swift
import UIKit

class ViewController: UIViewController, AppodealInterstitialDelegate {
    override func viewDidLoad() {
        super.viewDidLoad()
        Appodeal.setInterstitialDelegate(self)
    }
    
    //MARK: - AppodealInterstitialDelegate
    
    func interstitialDidLoadAdisPrecache(_ precache: Bool) {
        
    }
    
    func interstitialDidFailToLoadAd() {
        
    }

    func interstitialWillPresent() {
        
    }

    func interstitialDidDismiss() {
        
    }

    func interstitialDidClick() {
        
    }

}

```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).