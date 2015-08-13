# Banner Integration for iOS
Banner ads usually appear at the top or bottom of your app’s screen. 
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating banner ads in your app, you’ll need to go through the steps in our [Getting Started Guide Swift](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started-Swift) to create an account on Appodeal and integrate the SDK into your project.

## Basic integration

```swift
import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        
        // init ad banner
        Appodeal.showAd(AppodealShowStyle.BannerTop, rootViewController: self)
    }
}
```

## Delegate callbacks (optional)

`AppodealBannerDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an ad banner has successfully loaded, or when an ad banner is about to appear.
To handle callbacks you need implement `AppodealBannerDelegate` protocol.

```swift
import UIKit

class ViewController: UIViewController, AppodealBannerDelegate {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        //Remember to set the delegate before making the request for an ad
        Appodeal.setBannerDelegate(self)
    }
    
    //MARK: - AppodealBannerDelegate
    
    func bannerDidLoadAd() {
        
    }
    
    func bannerDidFailToLoadAd() {
        
    }

    func bannerDidClick() {
        
    }
}
```
## Banner position on the screen (optional)

Appodeal Ads supports the following banner positions:

`BannerBottom` - pin ad banner at bottom

For example:
```swift
// pin ad banner at Bottom of the screen
Appodeal.showAd(AppodealShowStyle.BannerBottom, rootViewController: self)
```

`BannerTop` - pin ad banner at top

For example:
```swift
// pin ad banner at Top of the screen
Appodeal.showAd(AppodealShowStyle.BannerTop, rootViewController: self)
```

`BannerCenter` - pin ad banner at center

For example:
```swift
// pin ad banner at Center of the screen
Appodeal.showAd(AppodealShowStyle.BannerCenter, rootViewController: self)
```

You can also adds Appodeal banner to your view hierarchy manually.

For example:
```swift
override func viewWillAppear(animated: Bool) {
     super.viewWillAppear(animated);
        
     self.view.addSubview(Appodeal.banner())
     Appodeal.banner().frame = CGRectMake(0, 0, self.view.bounds.size.width, APPODEAL_BANNER_HEIGHT)
}
```

To remove banner from your view hierarchy:
```swift
Appodeal.hideBanner()
```

If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).