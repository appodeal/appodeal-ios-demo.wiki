# Banner Integration for iOS
Banner ads usually appear at the top or bottom of your app’s screen. 
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating banner ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/appodeal/ios-sdk/wiki/Getting-Started) to create an account on Appodeal and integrate the SDK into your project.

## Basic integration

```objective-c
#import "YourViewController.h"
#import <AppodealAds/Appodeal.h>

@implementation YourViewController

@interface YourViewController ()

@end

- (void)viewDidLoad
{
    [super viewDidLoad];

    // init ad banner
    [Appodeal show:self adType:BANNER_BOTTOM];
}
```

## Delegate callbacks (optional)

`AODAdViewDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an ad banner has successfully loaded, or when an ad banner is about to appear.
To handle callbacks you need implement `AODAdViewDelegate` protocol.

```objective-c
@protocol AODAdBannerDelegate <NSObject>

@required

- (UIViewController *)viewControllerForPresentingModalView;

@optional

- (void)onAdBannerLoaded:(UIView*)bannerView;
- (void)onAdBannerFailedToLoad;
- (void)onAdBannerShown;
- (void)onAdBannerClicked;

@end
```

These methods may be implemented in either a separate object like a view controller:
```objective-c
#import "YourViewController.h"
#import <AppodealAds/Appodeal.h>

@interface YourViewController () <AODAdBannerDelegate>

@end
```

Remember to set the delegate before making the request for an ad:

```objective-c
[Appodeal setBannerDelegate:self];
```

## Banner position on the screen (optional)

By default banner pin at bottom of the screen.

Appodeal Ads supports the following banner positions:

`BANNER_BOTTOM` - pin ad banner at bottom

`BANNER_TOP` - pin ad banner at top

`BANNER_VIEW` - pin ad banner in custom UIView

`BANNER_CENTER` - pin ad banner at center

For example:
```objective-c
// pin ad banner at top of the screen
[Appodeal show:self adType:BANNER_TOP];
```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).