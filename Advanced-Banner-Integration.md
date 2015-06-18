# Advanced Banner Integration for iOS

## Incorporating into a Table View

Perfecting the look of your application is challenging, and incorporating ads into your application requires careful thinking. When using the Appodeal SDK with Table Views in iOS, a typical challenge is that ads do not stay docked properly to a certain position on the screen.

### Solution

In this example, the AODAdView is initialized with a frame that has an origin at the bottom of the screen.

```objective-c
#import "YourTableViewController.h"
#import <AppodealAds/Appodeal.h>

@implementation YourTableViewController

@interface YourTableViewController ()

@property (nonatomic, strong) UIView *bannerView;

@end

- (void)viewDidLoad
{
    [super viewDidLoad];

    [Appodeal setBannerDelegate:self];
    [Appodeal show:self adType:BANNER_VIEW];
}

...

- (CGFloat)tableView:(UITableView *)tableView
	heightForFooterInSection:(NSInteger)section
{
    CGFloat height = self.bannerView.frame.size.height;
    return height;
}

-(UIView *)tableView:(UITableView *)tableView viewForFooterInSection:(NSInteger)section 
{
    UIView *footerView = nil;
    footerView = self.bannerView;
    return footerView;
}

//////// Banner delegate

- (void)onAdBannerLoaded:(UIView*)bannerView {
    NSLog(@"banner view loaded");
    self.bannerView = bannerView;
    [self.tableView addSubview:self.bannerView];
    [self.tableView reloadData];
}
```