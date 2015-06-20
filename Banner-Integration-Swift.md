# Banner Integration for iOS
Banner ads usually appear at the top or bottom of your app’s screen. 
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating banner ads in your app, you’ll need to go through the steps in our [Getting Started Guide Swift](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started-Swift) to create an account on Appodeal and integrate the SDK into your project.

## Basic integration

```swift
import UIKit

class ViewController: UIViewController {
    var bannerView: AODAdView  =   AODAdView()

    override func viewDidLoad() {
        super.viewDidLoad()
        
        // init ad banner
        Appodeal.show(self, BANNER)
    }
}
```

## Delegate callbacks (optional)

`AODAdViewDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an ad banner has successfully loaded, or when an ad banner is about to appear.
To handle callbacks you need implement `AODAdViewDelegate` protocol.

```swift
import UIKit

class ViewController: UIViewController, AODAdBannerDelegate {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        //Remember to set the delegate before making the request for an ad
        Appodeal.setBannerDelegate(self)
    }
    
    //MARK: - AODAdBannerDelegate
    
    func onAdBannerLoaded(bannerView: UIView!) {
        NSLog("AdBanner did load");
    }
    
    func onAdBannerFailedToLoad() {
        NSLog("AdBanner did failed to load");
    }
    
    func onAdBannerShown() {
        NSLog("AdBanner has been shown");
    }

    func onAdBannerClicked() {
        NSLog("Will Leave Application From Ad");
    }
}
```
## Banner position on the screen (optional)

By default banner pin at bottom of the screen.

Appodeal Ads supports the following banner positions:

`BANNER_BOTTOM` - pin ad banner at bottom

`BANNER_TOP` - pin ad banner at top

`BANNER_VIEW` - pin ad banner in custom UIView

`BANNER_CENTER` - pin ad banner at center

For example:
```swift
// pin ad banner at top of the screen
Appodeal.show(self, BANNER_TOP)
```

## Testing mode (optional)

```swift
self.bannerView.testing = true;
```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).