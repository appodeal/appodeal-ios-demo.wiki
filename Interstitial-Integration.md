# Interstitial Integration for iOS
Interstitial ads provide full-screen experiences, commonly incorporating rich media to offer a higher level of interactivity than banner ads.
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating interstitial ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/appodeal/ios-sdk/wiki/Getting-Started) to create an account on Appodeal and integrate the SDK into your project.


## Basic integration

```objective-c
#import "YourViewController.h"
#import <Appodeal/Appodeal.h>

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

     // show full screen banner
    [Appodeal showAd:AppodealShowStyleInterstitial rootViewController:self];
}
```

## Delegate callbacks (optional)

`AppodealInterstitialDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an interstitial has successfully loaded, or when an interstitial is about to appear.
To handle callbacks you need implement `AppodealInterstitialDelegate ` protocol.

```objective-c
#import "YourViewController.h"
#import <Appodeal/Appodeal.h>

@interface YourViewController () <AppodealInterstitialDelegate>

@end

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

     // set delegate
    [Appodeal setInterstitialDelegate:self];
}

- (void)interstitialDidLoadAdisPrecache:(BOOL)precache {
     NSLog(@"interstitial did load");
}

- (void)interstitialDidFailToLoadAd {
     NSLog(@"interstitial failed to load");
}

- (void)interstitialWillPresent {
     NSLog(@"interstitial will be shown");
}

- (void)interstitialDidClick {
     NSLog(@"interstitial has been clicked");
}

- (void)interstitialDidDismiss {
     NSLog(@"interstitial has been closed or dismissed");
}
```

If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).