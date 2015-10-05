## Hidding your banner 
```
[Appodeal showAd:AppodealShowStyleBannerBottom rootViewController:self];
[Appodeal hideBanner];
```
Important: for banners rootViewController must be instance of class UIViewController

## Controlling the size of your banner
Appodeal banner automatically change size in dependce of device screen. it can be:

|   |   |   |
|---|---|---|
| kAppodealUnitSize_320x50 | 320x50 | iPhone/iPod touch in portrait mode |
| kAppodealUnitSize_300x250 | 300x250 |   |
| kAppodealUnitSize_728x90 | 728x90 | IPad mode |

## Using banner delegate
Set your view controller as a delegate so it is able to receive callbacks from the banner ad.
Add the AppodealBannerDelegate to the header file
```
@interface YourViewController : UIViewController <AppodealBannerDelegate>
Use setBannerDelegate method before you call method showAd:
	[Appodeal setBannerDelegate:self];
      	[Appodeal showAd:AppodealShowStyleBannerBottom rootViewController:self];
```
Implement the following functions:
```
- (void)bannerDidLoadAd;
- (void)bannerDidFailToLoadAd;
- (void)bannerDidClick;
```

## Using a fixed origin for your banner
If you choose to locate the banner in a fixed origin rather than the view's top or bottom, simply pass the required origin point (x,y) upon initialization as explain in the following example
Locating your banner 50 pixels above the view's bottom:
```
CGRect frame = CGRectMake(0.0f, self.view,frame.size.heigth - 100.0f, 320.0f, 50.0ft);        
       	UIView *banner = [Appodeal banner];
       	[banner setFrame:frame];
	[self.view addSubview: banner];
```
To use a different banner origin in a specific layout, implement Appodeal banner as UIView element and set your own frame for it.

## Changing the banner size and origin upon rotation
Appodeal banners automatically change thier size upon rotation

## Showing banners in UITableView

You can add appodeal banner to table footer view
In case of table footer view: 
You need to import the Appodeal.h in your view controller and add the following lines to the header file for each view in which you would like to show an ad
```
#import <Appodeal.h>
@interface YourTableViewController : UITableViewController
```
Call method showAd: with type AppodealShowStyleBannerTop, AppodealShowStyleBannerCenter or AppodealShowStyleBannerBottom in viewDidLoad.

Next use function hideBanner to banner doesn’t show when it fifnish to load.

Configure tableFooterView and custom frame for appodeal banner. Add appodeal banner as subview to tableFooterView.
```
-(void) viewDidLoad{
    [Appodeal showAd:AppodealShowStyleBannerBottom rootViewController:self.parentViewController];
    [CGFloat height = UI_USER_INTERFACE_IDIOM() == UIUserInterfaceIdiomPhone ? 50.0f : 90.0f;
    CGRect frame = CGRectMake(0.0f, 0.0f, 320.0f, height);
   [Appodeal hideBanner];
    tableView.tableFooterView = nil;
    UIView *banner = [Appodeal banner];
    [banner setFrame:frame];
    tableView.tableFooterView = banner;
}
```
**Important:** for banners rootViewController must be instance of class UIViewController