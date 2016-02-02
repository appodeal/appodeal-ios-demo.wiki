# Native ads for iOS
A "Native Ad"  gives you the opportunity to design and control the mobile app ad exactly as you would like it. Using Native Ads, you can create an ad experience that perfectly fits your application's design, flow, content and functionality.

## Basic integration

Import the AppodealNativeAdService.h in your view controller and add the following lines to the header file for each view in which you would like to show an ad. 
```swift
import UIKit
import Appodeal

class YourViewController : UIViewController {
    var adService: AppodealNativeAdService! // Should set
}
```

Initialize Appodeal native ad service object, you can do this in viewDidLoad method and call loadAd method. Capacity is the parameter that notify service how mush native ads it must to load:
```swift
override func viewDidLoad() {
    adService.init()
    adService.loadAd()
}
```

## Using NativeAd delegates

Set your view controller as a delegate so it is able to receive callbacks from the native ad service.
Add the AppodealNativeAdServiceDelegate to the header file
```swift
import UIKit
import Appodeal

class YourViewController : UIViewController, AppodealNativeAdServiceDelegate {
    var adService: AppodealNativeAdService! // should insert
}
```
After your initialize appodeal native ad object set delegate:
```swift
    override func viewDidLoad(){
        adService.init()
        adService.setDelegate(self)
        adService.loadAd();
    }
```
Impliment the following functions 
```swift
    func nativeAdServiceDidLoad(naiveAd: AppodealNativeAd!)
    func nativeAdServiceDidFailedToLoad()
```
Method nativeAdServiceDidLoad return instance of native ad. You also call loadAd several times to get more native ad. 
```swift
   func nativeAdServiceDidLoad(naiveAd: AppodealNativeAd!)
       adService.loadAd()
       //Do you staff here
}
```
## Using native media view

AppodealNativeAd provides video ads. You can show it with AppodealNativeMediaView. That object created with native ad and rootViewController. Instance of AppodealNativeMediaView show image from native ad as placeholder. After this you can set boolean flags to mediaView: shouldAutoplay and fullscreenSupport. If you set shouldAutoplay to YES, and call prepareToPlay method and native ad contents video, media view start to cach video. When video will be ready mediaView show watch button. When user tap on button video start to play. This video can be skipped after 5 seconds. If fullscreenSupport set to YES and user tap on video mediaView show fullscreen. When video completed media view show image.

```swift
  func nativeAdServiceDidLoad(nativeAd: AppodealNativeAd!) {
    var mediaVew = AppodealNativeMediaView!()
    mediaVew =  AppodealNativeMediaView.init(nativeAd: nativeAd, andRootViewController: self)
    mediaVew.frame = CGRectMake(0, 0, 100, 100)
    self.view.addSubview(mediaVew)
    mediaVew.shouldAutoplay = true
    mediaVew.fullscreenSupport = true
    mediaVew.prepareToPlay()
  }
```
If you don't set shouldAutoplay to YES and want you also need to call prepareToPlay. After you need to call play method. Also you can set mute before playing video:
```swift
  func nativeAdServiceDidLoad(nativeAd: AppodealNativeAd!) {
      var mediaVew = AppodealNativeMediaView!()
      mediaVew =  AppodealNativeMediaView.init(nativeAd: nativeAd, andRootViewController: self)
      mediaVew.frame = CGRectMake(0, 0, 100, 100)
      self.view.addSubview(mediaVew)
      mediaVew.shouldAutoplay = false
      mediaVew.fullscreenSupport = true
      mediaVew.prepareToPlay()
      mediaVew.setMute(false)
      mediaVew.play()
  }
```
## Using native media view callbacks

```swift
class  YourViewController : UIViewController, AppodealNativeMediaViewDelegate {

  func nativeAdServiceDidLoad(nativeAd: AppodealNativeAd!) {
    var mediaVew = AppodealNativeMediaView!()
    mediaVew =  AppodealNativeMediaView.init(nativeAd: nativeAd, andRootViewController: self)
    mediaVew.frame = CGRectMake(0, 0, 100, 100)
    self.view.addSubview(mediaVew)
    mediaVew.shouldAutoplay = true
    mediaView.delegate = self
    mediaVew.fullscreenSupport = true
    mediaVew.prepareToPlay()
  }

    //MARK: AppodealNAtiveAdServiceDelegate

  func mediaViewReady() {
      //Here you can call play if you don't use autoplay
  }
  func mediaViewError() {
  }

  func mediaViewStartPlaying(){  
  }

  func mediaViewPresentFullScreen(){  
  }

  func mediaViewCompleteVideoPlaying(){  
  }

  func mediaViewSkip(){  
  }
}
```

## Appodeal Ad Choices View

Most of ads networks require to use daa privacy view in native ad. You should to create AppodealAdChoicesView and add it to your native view hierarchy. AppodealAdChoicesView mustn't overlap any assets or be overlapped by any assets. Size of this icon should be 24x24 or more. If this element not requier by networks ad choices view return nil. 

```swift
class YourViewController : UIViewController {
  func nativeAdServiceDidLoad(nativeAd: AppodealNativeAd!) {
          let adChoicesView = AppodealAdChoicesView.init(nativeAd: nativeAd)
          adChoicesView.frame = CGRectMake(0, 0, 24, 24)
          nativeView.addSubview(adChoicesView)
      }
```

**Important:** If you use templates you don't need to do this.

## Appodeal native ad structure 
Appodeal native ad contains next fields:

|   |   |   |
|---|---|---|
| NSString *title; | required field | title of ads |
| NSString *subtitle | unrequired field| | subtitle of ads |
| NSString *descriptionText | unrequired field | description of ads | 
| NSString *callToActionText | required field | call to action text|
| NSString *contentRating | unrequited field | content rating |
| NSNumber *starRating | unrequired field | means of star rating |
| AppodealImage *image | contains image size and url, unrequired field | image |
| AppodealImage *icon | contains icon size and url, required field | icon |

## Show native ads by usage default templates

Appodeal SDK provides 5 types of default templates for native ads: 
* AppodealNativeAdTypeNewsFeed
* AppodealNativeAdTypeContentStream
* AppodealNativeAdTypeContentWall
* AppodealNativeAdTypeBanner320x50
* AppodealNativeAdTypeBanner728x90

If you want to use some of this templates you should add AppodealNativeAdView.h and AppodealNativeAd.h in your view contoller: 
```swift
import Appodeal
import UIKit

class YourViewController : UIViewController, AppodealNativeAdServiceDelegate {
    var adView: AppodealNativeAdView!
    var adService: AppodealNativeAdService!
}
```

You should delegate AppodealNativeAdServiceDelegate, initialize and load native ad and initialize nativeAdView when native ad did load. You can use following code to do this:
```swift
   override func viewDidLoad(){
       adService.init()
       adService.setDelegate(self)
       adService.loadAd()
    }
   func nativeAdServiceDidLoad(naiveAd: AppodealNativeAd) {
    let attributes = AppodealNativeAdViewAttributes();
    let adView = AppodealNativeAdView.nativeAdViewWithType(AppodealNativeAdTypeNewsFeed, nativeAd: nativeAd, attributes: attributes, rootViewController: self)
    self.view addSubview(adView)
}
```

**Important:** don’t forget to intitalize  AppodealNativeAdViewAttributes. You can customize default templates by attributes before initializing templates. 

## Structure of AppodealNativeAdViewAttributes

|   |   |   |
|---|---|---|
| CGFloat width | width of template, default - 320 | nessesary for all types of templates |
| CGFloat heigth | hiegth of template, default - 320 | nessesary for all types of templates |
| CGFloat iconWidth | width of icon, default - 50 | nessesary for news feed and content stream| 
| CGFloat iconHeigtht; | heigth of icon, default - 50 | nessesary for news feed and content stream |
| UIFont*titleFont | font of title | nessesary for news feed and content stream |
| UIColor *titleFontColor | color of title text | nessesary for news feed and content stream |
| UIFont *descriptionFont | font of description | nessesary for content stream |
| UIColor *descriptionFontColor | color of description | nessesary for content stream |
| UIColor *subtitleColor | color of subtitile | nessesary for news feed and content stream | 
| UIFont *subtitleFont | font of subtitle | nessesary for news feed and content stream |
| UIFont *buttonTitleFont | button color | nessesary for news feed and content stream |
| BOOL roundedIcon | YES - icon is being round, NO -  icon is being square |nessesary for news feed and content stream |
| BOOL sponsored | YES - show sponsored text, NO - show Ads icon | nessesary for all types of templates |
| UIColor *starRatingColor | color of star rating | nessesary for news feed and content stream |

## Customize default templates

You can customize default templates by usage attributes. Initialize AppodealNativeAdViewAttributes and set your property. After you can use appodeal native template. For example:
```swift
   func nativeAdServiceDidLoad(){
       let attributes = AppodealNativeAdViewAttributes()
       attributes.setIconHeigtht(45)
       attributes.setIconWidth(45)
       attributes.setWidth(300)
       attributes.setHeigth(200)
       attributes.setRoundedIcon(NO)
       attributes.sponsored(YES)
       let adView = AppodealNativeAdView.nativeAdViewWithType(type: AppodealNativeAdTypeContentSream, nativeAd:nativeAd, attributes: attributes, rootViewController: self)
       self.view addSubview(adView)

}
```

## Get right proportions of template frame

AppodealNativeAdTypeNewsFeed’s heigth should be more than icon’s heigth. We recomended use:
```swift
    attributes.setIconHeigtht(45)
    attributes.setHeigth(attributes.iconHeigtht+10)
```
Also width should be more than 200.
AppodealNativeAdTypeContentWall’s size should be proportional to appodealNativeAd image, you can use the following code if you need your own width:
```swift
    attributes.setWidth(YOUR_OWN_WIDTH)
    attributes.setHiegth(nativeAd.image.size.width*attributes.width/nativeAd.image.size.heigth)
```
if you want your own height
```swift
    attributes.setHeigh(YOUR_OWN_HEIGTH)
    attributes.setWidth(nativeAd.image.size.hiegth*attributes.heigth/nativeAd.image.size.width)
```
AppodealNativeAdTypeContentStream also should be proportional to appodealNativeAd image, you can use the following code if you need your own width:
```swift
    attributes.setWidth(YOUR_OWN_WIDTH)
    attributes.setHeight(nativeAd.image.size.height/nativeAd.size.width*(attributes.width-10)+95+attributes.iconHeight)
//if you want to your own height
    attributes.setHeight(YOUR_OWN_HIEGTH)
    attributes.setWidth(nativeAd.size.width*(attributes.heigth-95-attributes.iconHeigtht)/nativeAd.size.heigth+10)
```
Some networks don't return size for big images, and Appodeal SDK return CGSizeZero for that. Be sure to check size of images. For example, use something like with: 
```swift
attributes.width = YOUR_OWN_WIDTH;
if ad.image.size == CGSizeZero {
        attributes.setHeight(320)
    } else
        attributes.setHeigth(ad.image.size.height/ad.image.size.width*(attributes.width-10)+95+attributes.iconHeigtht)
}
```
**Important:** if you don’t use following examples, we can’t ensure correct display of templates.

## Using a fixed origin for your native ad view

If you choose to locate the native ad view in a fixed origin rather than the view's top or bottom, simply pass the required origin point (x,y) upon initialization as explain in the following example
Locating your native ad 50 pixels above the view's top: 
```swift
    let adView = AppodealNativeAdView.nativeAd(type: AppodealNativeAdTypeNewsFeed, nativeAd: adService.nextAd(), attributes: attributes, rootViewController: self)
    
    adView.setFrame(CGRectMake(0,50, attributes.width, attributes.height))
    self.view addSubview(adView)
```
## Using a custom view for native ad

You also can use your own view to display native ad. When you do this don’t forget to call attachToView method. 
```swift
    ad attachTo(view: customView, viewController:self)
```
And implement detachFromView method in case you change view for appodeal native ads:
```swift
    ad.detachFromView()
```