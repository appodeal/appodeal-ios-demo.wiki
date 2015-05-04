# Video Integration for iOS
Video ads provide full-screen experiences, commonly incorporating rich media to offer a higher level of interactivity than banner and interstitial ads.
Adding one to your app takes just a few lines of code.

## Prerequisites

Before integrating video ads in your app, you’ll need to go through the steps in our [Getting Started Guide](https://github.com/appodeal/ios-sdk/wiki/Getting-Started) to create an account on Appodeal and integrate the SDK into your project.

## Basic integration

```objective-c
#import "YourViewController.h"
#import <AppodealAds/Appodeal.h>

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

     // show full screen banner
    [Appodeal showVideoAd:self]; // Note: You need to pass active View Controller as parameter.
}
```

## Delegate callbacks (optional)

`AODVideoAdDelegate` includes a variety of optional callbacks that you can use to be notified of events, e.g. when an video ad has successfully loaded, or when an video ad did complete then you can reward user virtual currency.
To handle callbacks you need implement `AODVideoAdDelegate` protocol.

```objective-c
#import "YourViewController.h"
#import <AppodealAds/Appodeal.h>

@interface YourViewController () <AODVideoAdDelegate>

@end

@implementation YourViewController

- (void)viewDidLoad
{
    [super viewDidLoad];

     // set delegate
    [Appodeal setVideoAdDelegate:self];
}

#pragma mark - <AODVideoAdDelegate>

- (void)onVideoAdDidLoad:(NSString*)adName {
     NSLog(@"video ad from %@ did load", adName);
}

- (void)onVideoAdDidFailToLoad:(NSString*)adName {
     NSLog(@"video ad from %@ failed to load", adName);
}

- (void)onVideoAdDidAppear:(NSString*)adName {
     NSLog(@"video ad from %@ failed to load", adName);
}

- (void)onVideoAdDidReceiveTapEvent:(NSString*)adName {
     NSLog(@"video ad from %@ has been clicked", adName);
}

- (void)onVideoAdDidDisappear:(NSString*)adName {
     NSLog(@"video ad from %@ has been closed or dismissed", adName);
}

- (void)onVideoAdShouldRewardUser:(NSString*)adName reward:(int)amount {
     NSLog(@"video ad from %@ has been completed and user rewarded %d virtual currency", adName, amount);
}
```
 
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

    // show full screen banner
    [Appodeal showVideoAd:self];
}
```
If you encounter any issues, do not hesitate to contact our happy support team
at [ios@appodeal.com](mailto:ios@appodeal.com).