# Banner Integration for iOS
Banner ads usually appear at the top or bottom of your app’s screen. 
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating banner ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/appodeal/ios-sdk/wiki/Getting-Started) to create an account on Appodeal and integrate the SDK into your project.

## Appodeal iOS SDK light version only with banners and interstitials ads      
![](https://img.shields.io/badge/version-v0.5.4-brightgreen.svg)  
If you need **only banner or interstitials** ads in your app please use light SDK version.   
To download and incorporate the Appodeal iOS SDK into your project using Cocoapods, add the following line to your project's Podfile:
```objective-c
platform :ios, '7.1'   

source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/appodeal/CocoaPods.git'

pod 'Appodeal', '0.5.4-light.bannersinterstitials'

target 'Name of you project' do

end
```
## Basic Integration

```objective-c
#import "YourViewController.h"
#import <Appodeal/Appodeal.h>

@implementation YourViewController

@interface YourViewController ()

@end

- (void)viewDidLoad
{
    [super viewDidLoad];

    // init ad banner
    [Appodeal showAd:AppodealShowStyleBannerBottom rootViewController:self];
}
```

## Banner Delegate

`AppodealBannerDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an ad banner has successfully loaded, or when an ad banner is about to appear.
To handle callbacks you need implement `AppodealBannerDelegate` protocol.

```objective-c
@protocol AppodealBannerDelegate <NSObject>

@optional

- (void)bannerDidLoadAd;

- (void)bannerDidFailToLoadAd;

- (void)bannerDidClick;

@end
```

These methods may be implemented in either a separate object like a view controller:
```objective-c
#import "YourViewController.h"
#import <Appodeal/Appodeal.h>

@interface YourViewController () <AppodealBannerDelegate>

@end
```

Remember to set the delegate before making the request for an ad:

```objective-c
[Appodeal setBannerDelegate:self];
```

## Banner Position on the Screen

Appodeal supports the following banner positions:

`AppodealShowStyleBannerBottom` - pins ad banner at bottom

For example:
```objective-c
// pin ad banner at Bottom of the screen
[Appodeal showAd:AppodealShowStyleBannerBottom rootViewController:self];
```
`AppodealShowStyleBannerTop` - pins ad banner at top

For example:
```objective-c
// pin ad banner at Top of the screen
[Appodeal AppodealShowStyleBannerTop rootViewController:self];
```
`AppodealShowStyleBannerCenter` - pins ad banner at center

For example:
```objective-c
// pin ad banner at Center of the screen
[Appodeal AppodealShowStyleBannerCenter rootViewController:self];
```
You can also adds Appodeal banner to your view hierarchy manually.

For example:
```objective-c
- (void)viewWillAppear:(BOOL)animated
{
    [super viewWillAppear:animated];

    [self.view addSubview:[Appodeal banner]];
    [Appodeal banner].frame = CGRectMake(0, 0, self.view.bounds.size.width, APPODEAL_BANNER_HEIGHT);
}
```

To remove banner from your view hierarchy:
```objective-c
[Appodeal hideBanner];
```

## Advanced Banner View Integration

If basic integration is not appropriate due complex views hierarchy of your app your can use `AppodealBannerView` `UIView` subclass to integrate banners.


```objective-c
#import "YourViewController.h"
#import <Appodeal/Appodeal.h>

@interface YourViewController () <AppodealBannerViewDelegate>
@end

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

    // required: init ad banner
    AppodealBannerView *bannerView = [[AppodealBannerView alloc] initWithSize:kAppodealUnitSize_320x50 rootViewController:self];

    // optional: set delegate
    bannerView.delegate = self;

    // required: add banner to superview and call -loadAd to start banner loading
    [self.view addSubview:bannerView];
    [bannerView loadAd];
}

// optional: implement any of AppodealBannerViewDelegate methods
- (void)bannerViewDidLoadAd:(AppodealBannerView *)bannerView {
    NSLog(@"Banner %@ did load!", bannerView);
}

- (void)bannerViewDidInteract:(AppodealBannerView *)bannerView {
    NSLog(@"Banner %@ did interact", bannerView);
}

- (void)bannerView:(AppodealBannerView *)bannerView didFailToLoadAdWithError:(NSError *)error {
    NSLog(@"Banner %@ did fail with error: %@", bannerView, error);
}

@end

```



If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).