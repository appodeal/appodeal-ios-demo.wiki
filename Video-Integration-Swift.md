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
        Appodeal.showAd(AppodealShowStyle.Video, rootViewController: self)
    }
}
```

## Delegate callbacks (optional)

`AppodealVideoDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an video ad has successfully loaded, or when an video ad did complete then you can reward user virtual currency.
To handle callbacks you need implement `AppodealVideoDelegate` protocol.

```swift
import UIKit

class ViewController: UIViewController, AppodealVideoDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()
        // set delegate
        Appodeal.setVideoDelegate(self)
    }
    
    //MARK: - AppodealVideoDelegate
    
    func videoDidLoadAd() {
        
    }
    
    func videoDidFailToLoadAd() {
        
    }

    func videoDidPresent() {
        
    }

    func videoWillDismiss() {
        
    }

    func videoDidFinish() {
        
    }

}

```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).