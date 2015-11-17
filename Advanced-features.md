##Enabling test mode

Appodeal.setTesting(true);

##Enabling logging


##Checking if ad is loaded

 Appodeal.isLoaded(adTypes);
      
To check if interstitial is loaded use Appodeal.isLoaded(Appodeal.INTERSTITIAL)
To check if video is loaded use Appodeal.isLoaded(Appodeal.VIDEO)
To check if rewarded video is loaded use Appodeal.isLoaded(Appodeal.REWARDED_VIDEO)
To check if banner is loaded use Appodeal.isLoaded(Appodeal.BANNER)
To check if any ad is loaded use Appodeal.isLoaded(Appodeal.ANY)


##Setting Interstitial callbacks


##Setting video callbacks

##Setting rewarded video callbacks


##Setting banner callbacks


##Enabling or disabling automatic caching

  Appodeal.setAutoCache(adTypes, false);
      
Should be used before SDK initialization.

To disable automatic caching for interstitials use Appodeal.setAutoCache(Appodeal.INTERSTITIAL, false)

To disable automatic caching for videos use Appodeal.setAutoCache(Appodeal.VIDEO, false)

To disable automatic caching for rewarded videos use Appodeal.setAutoCache(Appodeal.REWARDED_VIDEO, false)

To disable automatic caching for banners use Appodeal.setAutoCache(Appodeal.BANNER, false)

To disable automatic caching for all ads use Appodeal.setAutoCache(Appodeal.ALL, false)



##Disabling networks

        Appodeal.disableNetwork((Context)this, (String)network);
      
Available parameters: "amazon_ads", "applovin", "chartboost", "mopub", "unity_ads", "mailru", "facebook", "adcolony", "vungle", "liverail", "yandex", "startapp", "inmobi".

Should be used before SDK initialization.

##Disabling networks for ad type

  Appodeal.disableNetwork((Context)this, (String)network, adTypes);
      
Disabling specified network for specified adTypes. Example:


  Appodeal.disableNetwork(this, "startapp", Appodeal.BANNER | Appodeal.INTERSTITIAL)
      

##Disabling location permission check
To disable toast messages if ACCESS_COARSE_LOCATION permission is missing use the following method.


  Appodeal.disableLocationPermissionCheck();
      
Should be used before SDK initialization.
