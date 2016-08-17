# Video Integration for iOS
Video ads provide full-screen experiences, commonly incorporating rich media to offer a higher level of interactivity than banner and interstitial ads.
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating video ads in your app, you’ll need to go through the steps in our [Getting Started Guide Swift](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started-Swift) to create an account on Appodeal and integrate the SDK into your project.

## Rewarded (Non-skippable) Video Integration

>_Recommended video type for maximum revenue._

```swift
import UIKit
import Appodeal

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        Appodeal.showAd(AppodealShowStyle.RewardedVideo, rootViewController: self)
    }
}
```

## Rewarded (Non-skippable) Video Delegate Protocol

`AppodealRewardedVideoDelegate ` protocol includes a variety of optional methods that you can use to be notified of events, e.g. when an video ad has successfully loaded, or when an video ad did complete with reward (amount and name can be configured via Appodeal Dashboard).
To handle this events you need implement any of optional methods of `AppodealRewardedVideoDelegate ` protocol.

```swift
import UIKit
import Appodeal

class ViewController: UIViewController, AppodealRewardedVideoDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()
        // set delegate
        Appodeal.setRewardedVideoDelegate(self)
    }
    
    //MARK: - AppodealVideoDelegate
    
    func rewardedVideoDidLoadAd() {
        
    }
    
    func rewardedVideoDidFailToLoadAd() {
        
    }

    func rewardedVideoDidPresent() {
        
    }

    func rewardedVideoWillDismiss() {
        
    }

    func rewardedVideoDidFinish(rewardAmount : NSUInteger, name rewardName: NSString) {
        
    }

}

```

## Skippable Video Integration

```swift
import UIKit
import Appodeal

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        Appodeal.showAd(AppodealShowStyle.SkippableVideo, rootViewController: self)
    }
}
```

## Skippable Video Delegate Protocol

`AppodealSkippableVideoDelegate ` protocol includes a variety of optional methods that you can use to be notified of events, e.g. when an video ad has successfully loaded, or when an video ad did complete.
To handle this events you need implement any of optional methods of `AppodealSkippableVideoDelegate ` protocol.

```swift
import UIKit
import Appodeal

class ViewController: UIViewController, AppodealSkippableVideoDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()
        // set delegate
        Appodeal.setVideoDelegate(self)
    }
    
    //MARK: - AppodealSkippableVideoDelegate
    
    func skippableVideoDidLoadAd() {
        
    }
    
    func skippableVideoDidFailToLoadAd() {
        
    }

    func skippableVideoDidPresent() {
        
    }

    func skippableVideoWillDismiss() {
        
    }

    func skippableVideoDidFinish() {
        
    }

}

```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).