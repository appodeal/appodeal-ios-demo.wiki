# Advanced Banner Integration for iOS
Banner ads usually appear at the top or bottom of your app’s screen. 
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating banner ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/appodeal/ios-sdk/wiki/Getting-Started) to create an account on Appodeal and integrate the SDK into your project.

## Basic integration

```objective-c
#import "YourViewController.h"
#import <AppodealAds/Appodeal.h>

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

     // set ad banner in view controller
    [Appodeal setAdBannerInViewController:self delegate:nil];
}
```

## Delegate callbacks (optional)

`AODAdBannerDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an ad banner has successfully loaded, or when an ad banner is about to appear.
To handle callbacks you need implement `AODAdBannerDelegate` protocol.

```objective-c
#import "YourViewController.h"
#import <AppodealAds/Appodeal.h>

@interface YourViewController () <AODAdBannerDelegate>

@end

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

     // set ad banner in view controller and set delegate
    [Appodeal setAdBannerInViewController:self delegate:self];
}

#pragma mark - <AODAdBannerDelegate>

- (void)onAdBannerLoaded {
     NSLog(@"AdBanner did load");
}

- (void)onAdBannerFailedToLoad {
     NSLog(@"AdBanner failed to load");
}

- (void)onAdBannerShown {
     NSLog(@"AdBanner has been shown");
}

- (void)onAdBannerClicked {
     NSLog(@"onAdBanner has been clicked");
}

- (void)onAdBannerClosed {
     NSLog(@"onAdBanner has been closed or dismissed");
}
```

## Banner position on the screen (optional)

By default banner pin at bottom of the screen.
If you want you can pin ad banner at top `[Appodeal pinAdBannerAtTopOfScreen]` or at bottom `[Appodeal pinAdBannerAtBottomOfScreen]` 
 
## Testing mode (optional)

```objective-c
#import "YourViewController.h"
#import <AppodealAds/Appodeal.h>

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];
    // set testing mode
    [Appodeal setTesting:YES]; // Note: Disable before publish on App Store.

    // ad banner
    [Appodeal setAdBannerInViewController:self delegate:self];
}
```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).