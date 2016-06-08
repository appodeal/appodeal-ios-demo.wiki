##Enabling debug mode
To enable debug mode use following code before initialisation
```swift
    Appodeal.setDebugEnabled(YES)
```
##Enabling test mode
To enable test mode use following code before initialisation
```swift
    Appodeal.setTestingEnabled(true);
```
##Checking if ad is loaded
To check if interstitial is loaded:
```swift
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.Interstitial)
```
To check if skippable video is loaded:
```swift
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.SkippableVideo)
```
To check if video or interstitial is loaded:
```swift
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.VideoOrInterstitial)
```
To check if banner is loaded:
```swift
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.BannerTop)
//or
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.BannerCenter)
//or
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.BannerBottom)
```
To check if rewarded (non skippable) is loaded:
```swift
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.RewardedVideo)
//or
    Appodeal.isReadyForShowWithStyle(AppodealShowStyle.NonSkippableVideo)
```
##Enabling or disabling automatic caching

```swift
    Appodeal.setAutocache(NO, types:AppodealAdType.Interstitial)
```      
Should be used before SDK initialization.

To disable automatic caching for interstitials use, as default it's enabled:
```swift
    Appodeal.setAutocache(NO, types: AppodealAdType.Interstitial)
``` 
To disable automatic caching for skippable videos use, as default it's enabled: 
```swift
    Appodeal.setAutocache(NO, types: AppodealAdType.SkippableVideo)
``` 
To disable automatic caching for rewarded videos use, as default it's enabled:
 ```swift
     Appodeal.setAutocache(NO, types: AppodealAdType.RewardedVideo)
``` 
To disable automatic caching for banners use, as default it's disabled:
```swift
    Appodeal.setAutocache(NO, types: AppodealAdType.Banner)
``` 
To disable automatic caching for all ads use:
```swift
    Appodeal.setAutocache(NO, types: AppodealAdType.All)
``` 

##Disabling networks
```swift
    Appodeal.disableNetworkForAdType(AppodealAdType.All name: kAppodealAdMobNetworkName)
```     
Available parameters are state in AppodealNetworkNames.h.

Should be used before SDK initialization.

##Disabling networks for ad type
     
Disabling specified network for specified adTypes. Example:

```swift
    Appodeal.disableNetworkForAdType(AppodealAdType.Banner | AppodealAdType.Interstitial
                              name: kAppodealAdMobNetworkName)
```   
##Disabling location permission check

```swift
    Appodeal.disableLocationPermissionCheck()
```      
Should be used before SDK initialization.