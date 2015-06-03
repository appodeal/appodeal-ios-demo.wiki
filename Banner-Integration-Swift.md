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
        self.bannerView.rootController = self;
        self.bannerView.loadAd();
        self.view.addSubview(self.bannerView);
    }
}
```

## Delegate callbacks (optional)

`AODAdViewDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an ad banner has successfully loaded, or when an ad banner is about to appear.
To handle callbacks you need implement `AODAdViewDelegate` protocol.

```swift
import UIKit

class ViewController: UIViewController, AODAdViewDelegate {
    var bannerView: AODAdView  =   AODAdView()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        //Remember to set the delegate before making the request for an ad
        self.bannerView.delegate = self;
    }
    
    //MARK: - AODAdViewDelegate
    
    func viewControllerForPresentingModalView() -> UIViewController! {
        return self;
    }
    
    func adViewDidLoadAd(view: AODAdView!) {
        NSLog("AdBanner did load");
    }
    
    func adViewDidFailToLoadAd(view: AODAdView!) {
        NSLog("AdBanner did failed to load");
    }
    
    func willPresentModalViewForAd(view: AODAdView!) {
        NSLog("AdBanner has been shown");
    }
    
    func didDismissModalViewForAd(view: AODAdView!) {
        NSLog("Did Dismiss Modal View For Ad");
    }
    
    func willLeaveApplicationFromAd(view: AODAdView!) {
        NSLog("Will Leave Application From Ad");
    }
}
```
## Banner position on the screen (optional)

By default banner pin at bottom of the screen.

Appodeal Ads supports the following banner positions:

`kAODBannerPortraitTop` - pin ad banner at top with portrait orientation

`kAODBannerPortraitBottom` - pin ad banner at bottom with portrait orientation

`kAODBannerLandscapeTop` - pin ad banner at top with landscape orientation

`kAODBannerLandscapeBottom` - pin ad banner at bottom with landscape orientation

For example:
```swift
// pin ad banner at top of the screen
var bannerView: AODAdView  =   AODAdView(bannerType: kAODBannerPortraitTop)
```

## Testing mode (optional)

```swift
self.bannerView.testing = true;
```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).