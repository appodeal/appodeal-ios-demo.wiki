# Native ads for iOS
A "Native Ad"  gives you the opportunity to design and control the mobile app ad exactly as you would like it. Using Native Ads, you can create an ad experience that perfectly fits your application's design, flow, content and functionality.

## Basic integration

Import the <Appodeal/Appodeal.h> in your view controller and add the following lines to the header file for each view in which you would like to show an ad.
```objective-c
#import <Appodeal/Appodeal.h>
@interface YourViewController : UIViewController
@property (nonatomic, strong) APDNativeAdLoader* nativeAdLoader; // should insert
```

Initialize Appodeal native ad loader object, you can do this in viewDidLoad method and call loadAdWithType:capacity method:
```objective-c
- (void)viewDidLoad{
    _nativeAdLoader = [APDNativeAdLoader new];
    [_nativeAdLoader loadAdWithType:APDNativeAdTypeAuto capacity:CAPACITY_COUNT];
}
```

## Using NativeAd delegates

Set your view controller as a delegate so it is able to receive callbacks from the native ad loader.
Add the APDNativeAdLoaderDelegate to the header file
```objective-c
@interface YourViewController : UIViewController <APDNativeAdLoaderDelegate>
@property (nonatomic, strong) APDNativeAdLoader* nativeAdLoader; // should insert
```
After your initialize appodeal native ad loader object set delegate:
```objective-c
- (void)viewDidLoad{
     _nativeAdLoader = [APDNativeAdLoader new];
     _nativeAdLoader.delegate = self;
    [_nativeAdLoader loadAdWithType:APDNativeAdTypeAuto capacity:CAPACITY_COUNT];
}
```
Impliment the following functions
```objective-c
    - (void)nativeAdLoader:(APDNativeAdLoader *)loader didLoadNativeAds:(NSArray <APDNativeAd *>*)nativeAds;
    - (void)nativeAdLoader:(APDNativeAdLoader *)loader didFailToLoadWithError:(NSError *)error;
```
Method nativeAdLoader:didLoadNativeAds return array of native ad. You also call loadAdWithType:capacity several times to get more native ad.
```objective-c
- (void)nativeAdLoader:(APDNativeAdLoader *)loader didLoadNativeAds:(NSArray <APDNativeAd *>*)nativeAds{
     [_nativeAdLoader loadAdWithType:APDNativeAdTypeAuto capacity:CAPACITY_COUNT];
     //Do you staff here
}
```
## Using native media view

AppodealNativeAd provides video ads. You can show it with AppodealNativeMediaView. That object created with native ad and rootViewController. Instance of AppodealNativeMediaView show image from native ad as placeholder. After this you can set boolean flags to mediaView: shouldAutoplay and fullscreenSupport. If you set shouldAutoplay to YES, and call prepareToPlay method and native ad contents video, media view start to cach video. When video will be ready mediaView show watch button. When user tap on button video start to play. This video can be skipped after 5 seconds. If fullscreenSupport set to YES and user tap on video mediaView show fullscreen. When video completed media view show image.

```objective-c
    - (void)nativeAdServiceDidLoad: (AppodealNativeAd*) nativeAd {
      AppodealNativeMediaView* mediaView = [[AppodealNativeMediaView alloc] initWithNativeAd:nativeAd andRootViewController: self];
      [mediaView setFrame:YOUR_OWN_FRAME];
      [self.view addSubview: mediaView];
      mediaView.shouldAutoplay = YES;
      mediaView.fullscreenSupport = YES;
      [mediaView prepareToPlay];
    }
```
If you don't set shouldAutoplay to YES and want you also need to call prepareToPlay. After you need to call play method. Also you can set mute before playing video:
```objective-c
    - (void)nativeAdServiceDidLoad: (AppodealNativeAd*) nativeAd {
      AppodealNativeMediaView* mediaView = [[AppodealNativeMediaView alloc] initWithNativeAd:nativeAd andRootViewController: self];
      [mediaView setFrame:YOUR_OWN_FRAME];
      [self.view addSubview: mediaView];
      mediaView.shouldAutoplay = NO;
      mediaView.fullscreenSupport = YES;
      [mediaView prepareToPlay];
      [mediaView setMute: NO];
      [media play];
    }
```
## Using native media view callbacks

```objective-c
@interface YourViewController () <AppodealNativeMediaViewDelegate>

@end

@implementation YourViewController

    - (void)nativeAdServiceDidLoad: (AppodealNativeAd*) nativeAd {
      AppodealNativeMediaView* mediaView = [[AppodealNativeMediaView alloc] initWithNativeAd:nativeAd andRootViewController: self];
      [mediaView setFrame:YOUR_OWN_FRAME];
      [self.view addSubview: mediaView];
      mediaView.delegate = self;
      mediaView.shouldAutoplay = YES;
      mediaView.fullscreenSupport = YES;
      [mediaView prepareToPlay];
    }

    #pragma mark - AppodealNativeMediaViewDelegate

    - (void) mediaViewReady {
      //Here you can call play if you don't use autoplay
    }
    - (void) mediaViewError{
    }

    - (void) mediaViewStartPlaying{  
    }

    - (void) mediaViewPresentFullScreen{  
    }

    - (void) mediaViewCompleteVideoPlaying{  
    }

    - (void) mediaViewSkip{  
    }
```

## Appodeal Ad Choices View

Most of ads networks require to use daa privacy view in native ad. You should to create AppodealAdChoicesView and add it to your native view hierarchy. AppodealAdChoicesView mustn't overlap any assets or be overlapped by any assets. Size of this icon should be 24x24 or more. If this element not requier by networks ad choices view return nil. 

```objective-c
@interface YourViewController () <AppodealNativeMediaViewDelegate>

@end

@implementation YourViewController

    - (void)nativeAdServiceDidLoad: (AppodealNativeAd*) nativeAd {
    YourNaiveView* nativeView = [YourNaiveView nativeViewWithAd: nativeAd];
    AppodealAdChoicesView * adChoicesView = [[AppodealAdChoicesView alloc] initWithNativeAd:nativeAd];
    [adChoicesView setFrame: CGRectMake(0,0,24,24)];
    [nativeView addSubview: adChoicesView];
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
```objective-c
#import "AppodealNativeAd.h"
#import "AppodealNativeAdView.h "
#import "AppodealNativeAdService.h"

@interface YourViewController : UIViewController <AppodealNativeAdServiceDelegate>

@property (nonatomic, strong) AppodealNativeAdView* adView;
@property (nonatomic, strong) AppodealNativeAdService* adService;
```

You should delegate AppodealNativeAdServiceDelegate, initialize and load native ad and initialize nativeAdView when native ad did load. You can use following code to do this:
```objective-c
- (void)viewDidLoad{
    self.adService = [[AppodealNativeAdService alloc] init];
    self.adService.delegate = self;
    [self.adService loadAd];
}
- (void)nativeAdServiceDidLoad: (AppodealNativeAd*) nativeAd{
    AppodealNativeAdViewAttributes* attributes = [[AppodealNativeAdViewAttributes alloc] init];
    AppodealNativeAdView* adView = [AppodealNativeAdView nativeAdWithType: AppodealNativeAdTypeNewsFeed
                                                              andNativeAd: nativeAd
                                                            andAttributes: attributes
                                                       rootViewController: self];
    [self.view addSubview: adView];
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
```objective-c
- (void)nativeAdServiceDidLoad: (AppodealNativeAd*) nativeAd{
    AppodealNativeAdViewAttributes* attributes = [[AppodealNativeAdViewAttributes alloc] init];
    attributes.iconHeigtht = 45;
    attributes.iconWidth = 45;
    attributes.width = 300;
    attributes.heigth = 200;
    attributes.roundedIcon = NO;
    attributes.sponsored = YES;
    AppodealNativeAdView* adView = [AppodealNativeAdView nativeAdWithType: AppodealNativeAdTypeContentStream
                                                              andNativeAd: nativeAd
                                                            andAttributes: attributes
                                                       rootViewController: self];
   self.view addSubview: adView];
}
```

## Get right proportions of template frame

AppodealNativeAdTypeNewsFeed’s heigth should be more than icon’s heigth. We recomended use:
```objective-c
attributes.iconHeigtht = 45;
attributes.heigth = iconHeigtht+10
```
Also width should be more than 200.
AppodealNativeAdTypeContentWall’s size should be proportional to appodealNativeAd image, you can use the following code if you need your own width:
```objective-c
attributes.width = YOUR_OWN_WIDTH;
attributes.hiegth  = nativeAd.image.size.width*attributes.width/nativeAd.image.size.heigth;
```
if you want your own height
```objective-c
attributes.heigth = YOUR_OWN_HEIGTH;
attributes.widtn  = nativeAd.image.size.hiegth*attributes.heigth/nativeAd.image.size.width;
```
AppodealNativeAdTypeContentStream also should be proportional to appodealNativeAd image, you can use the following code if you need your own width:
```objective-c
attributes.width = YOUR_OWN_WIDTH;
attributes.heigth = nativeAd.image.size.height/nativeAd.size.width*(attributes.width-10)+95+attributes.iconHeigtht;
if you want to your own hiegth:
attributes.heigth = YOUR_OWN_HIEGTH;
attributes.width = nativeAd.size.width*(attributes.heigth-95-attributes.iconHeigtht)/nativeAd.size.heigth+10;
```
Some networks don't return size for big images, and Appodeal SDK return CGSizeZero for that. Be sure to check size of images. For example, use something like with:
```objective-c
attributes.width = YOUR_OWN_WIDTH;
if (CGSizeEqualToSize(_ad.image.size, CGSizeZero)){
        attributes.heigth = 320;
    } else
        attributes.heigth = _ad.image.size.height/_ad.image.size.width*(attributes.width-10)+95+attributes.iconHeigtht;
}
```
**Important:** if you don’t use following examples, we can’t ensure correct display of templates.

## Using a fixed origin for your native ad view

If you choose to locate the native ad view in a fixed origin rather than the view's top or bottom, simply pass the required origin point (x,y) upon initialization as explain in the following example
Locating your native ad 50 pixels above the view's top:
```objective-c
AppodealNativeAdView* adView = [AppodealNativeAdView nativeAdWithType: AppodealNativeAdTypeNewsFeed
                                                          andNativeAd: nativeAd
                                                        andAttributes: attributes
                                                   rootViewController: self];
[adView setFrame: CGRectMake(0,50, attributes.width, attributes.heigth)];
[self.view addSubview: adView];
```
## Using a custom view for native ad

You also can use your own view to display native ad. When you do this don’t forget to call attachToView method.
```objective-c
[_ad attachToView: customView viewController:self];
```
And implement detachFromView method in case you change view for appodeal native ads:
```objective-c
[_ad detachFromView];
```

**Important:**   
Don`t use **UIButton** for CTA. Make custom **UIView** element.  