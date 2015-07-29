# Video Integration for iOS
Video ads provide full-screen experiences, commonly incorporating rich media to offer a higher level of interactivity than banner and interstitial ads.
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating video ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/appodeal/ios-sdk/wiki/Getting-Started) to create an account on Appodeal and integrate the SDK into your project.

## Basic integration

```objective-c
#import "YourViewController.h"
#import <Appodeal/Appodeal.h>

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

     // show full screen banner
    [Appodeal showAd:AppodealShowStyleVideo rootViewController:self];
}
```

## Delegate callbacks (optional)

`AppodealVideoDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an video ad has successfully loaded, or when an video ad did complete then you can reward user virtual currency.
To handle callbacks you need implement `AppodealVideoDelegate` protocol.

```objective-c
#import "YourViewController.h"
#import <Appodeal/Appodeal.h>

@interface YourViewController () <AppodealVideoDelegate>

@end

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

     // set delegate
    [Appodeal setVideoDelegate:self];
}

#pragma mark - <AODVideoAdDelegate>

- (void)videoDidLoadAd {
     NSLog(@"video ad did load");
}

- (void)videoDidFailToLoadAd {
     NSLog(@"video ad failed to load");
}

- (void)videoDidPresent {
     NSLog(@"video ad did present");
}

- (void)videoWillDismiss {
     NSLog(@"video ad has been closed or dismissed");
}

- (void)videoDidFinish {
     NSLog(@"video ad has been finished and user should be rewarded");
}
```

If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).