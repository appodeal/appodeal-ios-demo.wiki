Cocos2d-x Integration
---

It's Cocos2d-x implementation of AppodealAds.

AppodealAds iOS Sdk
---

Thanks for taking a look at Appodeal! We take pride in having an easy-to-use, flexible monetization solution that works across multiple platforms.

Getting Started
---

> Before start with Appodeal integration, please go through this document in order to integrate Apoodeal iOS SDK to your project: [Getting Started](https://github.com/appodeal/appodeal-ios-demo/wiki/Getting-Started)

### Classes

Drag&Drop CCAppodeal.h and CCAppodeal.mm to your project in XCode.

### Configuration

Initialize AppodealAds:

```cpp
#include "CCAppodeal.h"
...
CCAppodeal::getInstance()->init("YOUR_APP_KEY");
```

### Banner
Show banner
```cpp
#include "CCAppodeal.h"
...
CCAppodeal::getInstance()->showBanner(kBannerPortraitBottom);
```
The banner is created only once at the start of the game.

### Interstitial
Show interstitial
```cpp
CCAppodeal::getInstance()->showInterstitial();
```

### Video
Show video
```cpp
CCAppodeal::getInstance()->showVideo();
```
---
