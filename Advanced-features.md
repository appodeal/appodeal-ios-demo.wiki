##Enabling debug mode
To enable debug mode use following code before initialisation
```objective-c
[Appodeal setDebugEnabled: YES]
```
##Enabling test mode
To enable test mode use following code before initialisation
```objective-c
[Appodeal setTestingEnabled: YES]
```
##Checking if ad is loaded
To check if interstitial is loaded:
```objective-c
[Appodeal isReadyForShowWithStyle: AppodealShowStyleInterstitial];
```
To check if skippable video is loaded:
```objective-c
[Appodeal isReadyForShowWithStyle: AppodealShowStyleSkippableVideo];
```
To check if video or interstitial is loaded:
```objective-c
[Appodeal isReadyForShowWithStyle: AppodealShowStyleVideoOrInterstitial];
```
To check if banner is loaded:
```objective-c
[Appodeal isReadyForShowWithStyle: AppodealShowStyleBannerTop];
//or
[Appodeal isReadyForShowWithStyle: AppodealShowStyleBannerCenter];
//or
[Appodeal isReadyForShowWithStyle: AppodealShowStyleBannerBottom]
```
To check if rewarded (non skippable) is loaded:
```objective-c
[Appodeal isReadyForShowWithStyle: AppodealShowStyleRewardedVideo];
//or
[Appodeal isReadyForShowWithStyle: AppodealShowStyleNonSkippableVideo];
```
##Enabling or disabling automatic caching

```objective-c
[Appodeal setAutocache: NO types:AppodealAdTypeInterstitial];
```      
Should be used before SDK initialization.

To disable automatic caching for interstitials use, as default it's enabled:
```objective-c
[Appodeal setAutocache: NO types:AppodealAdTypeInterstitial];
``` 
To disable automatic caching for skippable videos use, as default it's enabled: 
```objective-c
[Appodeal setAutocache: NO types:AppodealAdTypeSkippableVideo];
``` 
To disable automatic caching for rewarded videos use, as default it's enabled:
 ```objective-c
[Appodeal setAutocache: NO types:AppodealAdTypeRewardedVideo];
``` 
To disable automatic caching for banners use, as default it's disabled:
```objective-c
[Appodeal setAutocache: NO types:AppodealAdTypeBanner];
``` 
To disable automatic caching for all ads use:
```objective-c
[Appodeal setAutocache: NO types:AppodealAdTypeAll];
``` 

##Disabling networks
```objective-c
[Appodeal disableNetworkForAdType:AppodealAdTypeAll name:kAppodealAdMobNetworkName];
```     
Available parameters are state in AppodealNetworkNames.h.

Should be used before SDK initialization.

##Disabling networks for ad type
     
Disabling specified network for specified adTypes. Example:

```objective-c
 [Appodeal disableNetworkForAdType: AppodealAdTypeBanner | AppodealAdTypeInterstitial
                              name: kAppodealAdMobNetworkName];
```   
##Disabling location permission check

```objective-c
[Appodeal disableLocationPermissionCheck];
```      
Should be used before SDK initialization.