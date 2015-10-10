# Appodeal iOS SDK   
![](https://img.shields.io/badge/version-v0.4.9-brightgreen.svg)  ![](https://img.shields.io/badge/сocoapods-v0.5.1-brightgreen.svg) [![](https://img.shields.io/badge/download-here-red.svg)](https://s3-us-west-1.amazonaws.com/appodeal-ios/0.4.9/Appodeal.zip) [![](https://img.shields.io/badge/demo-project-blue.svg)](https://github.com/appodeal/appodeal-ios-demo)

Thanks for taking a look at Appodeal! We take pride in having an easy-to-use, flexible monetization solution that works across multiple platforms.

Sign up for an account at [http://appodeal.com/](http://appodeal.com/).

## Download

The Appodeal SDK is distributed as static library.

- **[Appodeal SDK.zip](https://s3-us-west-1.amazonaws.com/appodeal-ios/0.4.9/Appodeal.zip)**

The current version of the SDK is 0.4.9   
The current version of the SDK for Cocoapods is 0.5.1

## Integrating the Appodeal SDK

[**Getting Started Objective-C**](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started)

* [Interstitial integration](https://github.com/appodeal/appodeal-ios-demo/wiki/Interstitial-Integration) 
* [Banner integration](https://github.com/appodeal/appodeal-ios-demo/wiki/Banner-Integration)
* [Video integration](https://github.com/appodeal/appodeal-ios-demo/wiki/Video-Integration)
* [Native ads integration](https://github.com/appodeal/appodeal-ios-demo/wiki/Native-Ads-integration)

[**Getting Started Swift**](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started-Swift)

* [Interstitial integration (Swift)](https://github.com/appodeal/appodeal-ios-demo/wiki/Interstitial-Integration-Swift) 
* [Banner integration (Swift)](https://github.com/appodeal/appodeal-ios-demo/wiki/Banner-Integration-Swift)
* [Video integration (Swift)](https://github.com/appodeal/appodeal-ios-demo/wiki/Video-Integration-Swift)

**Appodeal iOS Unity plugin**   
* [Integration] (https://github.com/appodeal/appodeal-ios-demo/wiki/Unity-Plugin-Integration)

**Appodeal iOS Xamarin Binding**
* [Integration] (https://github.com/appodeal/Appodeal-iOS-Xamarin-Binding)

## Preparing Your Apps for iOS9 
To avoid a major drop in revenue publishers should turn off App Transport Security until further notice.

To ensure monetization with some adnetworks in Appodeal is not impacted, publishers should add the following to their plist file to allow any insecure connection:

<key>NSAppTransportSecurity</key> 
<dict> 
  <key>NSAllowsArbitraryLoads</key> 
  <true/> 
</dict> 
Developers can also edit the plist by adding `NSAppTransportSecurity` key of dictionary type with a dictionary element of `NSAllowsArbitraryLoads` of boolean type set to “Yes”.

![](https://s3.amazonaws.com/appodeal-images/ATS.png)


## Bitcode Setting in Xcode 7
The Appodeal SDK does not yet support enabling bitcode. You will need to disable this setting in your app by navigating to the target or project **Build Settings**. Under the Build Options section, set **Enable Bitcode** to **No**.
![](https://s3.amazonaws.com/appodeal-images/bitcode.png)

## **Updating your IDFA Settings**

when you submit your application to the App you need to update its "Advertising Identifier (IDFA)" settings in order to comply with Apple advertising policy.

On the "Advertising Identifier" section: 
* Turn-on "Yes" on the right pane 
* Opt-in the "Serve advertisements within the app" checkbox 
* Opt-in the confirmation checkbox under "Limit Ad tracking setting in iOS" 
![](https://s3.amazonaws.com/appodeal-images/idfa.png)   

## Advanced usage
* [User setting] (https://github.com/appodeal/appodeal-ios-demo/wiki/Set-user-settings)
* [Banner advanced integration] (https://github.com/appodeal/appodeal-ios-demo/wiki/Banner-advanced-usage)

## Demo project Appodeal iOS SDK
Appodeal provides a sample integration project available on [GitHub]  (https://github.com/appodeal/appodeal-ios-demo)  