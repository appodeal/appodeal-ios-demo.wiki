# Banner Integration for iOS
Banner ads usually appear at the top or bottom of your app’s screen. 
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating banner ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started) to create an account on Appodeal and integrate the SDK into your project.


## Basic Integration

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

## Banner Delegate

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

## Banner Position on the Screen

Appodeal supports the following banner positions:

`BannerBottom` - pins ad banner at bottom

For example:
```swift
// pin ad banner at Bottom of the screen
Appodeal.showAd(AppodealShowStyle.BannerBottom, rootViewController: self)
```
`BannerTop` - pins ad banner at top

For example:
```swift
// pin ad banner at Top of the screen
Appodeal.showAd(AppodealShowStyle.BannerTop, rootViewController: self)
```
`BannerCenter` - pins ad banner at center

For example:
```swift
// pin ad banner at Center of the screen
Appodeal.showAd(AppodealShowStyle.BannerCenter, rootViewController: self);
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
Appodeal.hideBanner();
```

## Advanced Banner View Integration

If basic integration is not appropriate due complex views hierarchy of your app your can use `AppodealBannerView` `UIView` subclass to integrate banners.


```swift
import UIKit
import Appodeal

class YourViewController : : UIViewController, AppodealBannerViewDelegate {

    override func viewDidLoad () {
        super.viewDidLoad()
        // required: init ad banner
        var bannerView: AppodealBannerView!
        bannerView.init(size: kAppodealUnitSize_320x50, rootViewController: self);

        // optional: set delegate
        bannerView.setDelegate(self);

        // required: add banner to superview and call -loadAd to start banner loading
        self.view addSubview(bannerView);
        bannerView.loadAd();
}

// optional: implement any of AppodealBannerViewDelegate methods
    func bannerDidLoadAdisPrecache(_ precache: Bool) {

    }

    func bannerDidFailToLoadAd() {

    }

    func bannerDidClick() {

    }
}

```



If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).