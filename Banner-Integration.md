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

@property (nonatomic, strong) AODAdView *bannerView;

@end

- (void)viewDidLoad
{
    [super viewDidLoad];

    // init ad banner
    // By default banner pin at bottom of the screen.
    self.bannerView = [[AODAdView alloc] init]; 
    self.bannerView.rootController = self;
    [self.bannerView loadAd];
    [self.view addSubview:self.bannerView];
```

## Delegate callbacks (optional)

`AODAdBannerDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an ad banner has successfully loaded, or when an ad banner is about to appear.
To handle callbacks you need implement `AODAdBannerDelegate` protocol.

```objective-c
@protocol AODAdViewDelegate <NSObject>

@required

- (UIViewController *)viewControllerForPresentingModalView;

@optional

- (void)adViewDidLoadAd:(AODAdView *)view;
- (void)adViewDidFailToLoadAd:(AODAdView *)view;
- (void)willPresentModalViewForAd:(AODAdView *)view;
- (void)didDismissModalViewForAd:(AODAdView *)view;
- (void)willLeaveApplicationFromAd:(AODAdView *)view;

@end
```

```objective-c
#import "YourViewController.h"
#import <AppodealAds/Appodeal.h>

@interface YourViewController () <AODAdViewDelegate>

@property (nonatomic, strong) AODAdView *bannerView;

@end

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

    // init ad banner and set delegate
    // By default banner pin at bottom of the screen.
    self.bannerView = [[AODAdView alloc] init]; 
    self.bannerView.delegate = self;
    self.bannerView.rootController = self;
    [self.bannerView loadAd];
    [self.view addSubview:self.bannerView];
}
```

## Banner position on the screen (optional)

By default banner pin at bottom of the screen.

Appodeal Ads supports the following banner positions:

`kAODBannerPortraitTop` - pin ad banner at top with portrait orientation

`kAODBannerPortraitBottom` - pin ad banner at bottom with portrait orientation

`kAODBannerLandscapeTop` - pin ad banner at top with landscape orientation

`kAODBannerLandscapeBottom` - pin ad banner at bottom with landscape orientation

You can init AODAdView with `AODBannerType` - `- (id)initWithBannerType:(AODBannerType)bannerType;`
 
## Testing mode (optional)

```objective-c
self.bannerView.testing = YES;
```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).