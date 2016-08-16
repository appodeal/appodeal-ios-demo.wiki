# Native ads for iOS
A "Native Ad"  gives you the opportunity to design and control the mobile app ad exactly as you would like it. Using Native Ads, you can create an ad experience that perfectly fits your application's design, flow, content and functionality.

## Basic integration

Import the <Appodeal/Appodeal.h> in your view controller and add the following lines to the header file for each view in which you would like to show an ad.
```objective-c
#import <Appodeal/Appodeal.h>
@interface YourViewController : UIViewController
@property (nonatomic, strong) APDNativeAdLoader* nativeAdLoader; // should insert
```

Initialize Appodeal native ad loader object, you can do this in viewDidLoad method and call loadAdWithType:capacity method:
```objective-c
- (void)viewDidLoad{
    _nativeAdLoader = [APDNativeAdLoader new];
    [_nativeAdLoader loadAdWithType:APDNativeAdTypeAuto capacity:CAPACITY_COUNT];
}
```

## Using NativeAd delegates

Set your view controller as a delegate so it is able to receive callbacks from the native ad loader.
Add the APDNativeAdLoaderDelegate to the header file
```objective-c
@interface YourViewController : UIViewController <APDNativeAdLoaderDelegate>
@property (nonatomic, strong) APDNativeAdLoader* nativeAdLoader; // should insert
```
After your initialize appodeal native ad loader object set delegate:
```objective-c
- (void)viewDidLoad{
     _nativeAdLoader = [APDNativeAdLoader new];
     _nativeAdLoader.delegate = self;
    [_nativeAdLoader loadAdWithType:APDNativeAdTypeAuto capacity:CAPACITY_COUNT];
}
```
Impliment the following functions
```objective-c
- (void)nativeAdLoader:(APDNativeAdLoader *)loader didLoadNativeAds:(NSArray <APDNativeAd *>*)nativeAds;
- (void)nativeAdLoader:(APDNativeAdLoader *)loader didFailToLoadWithError:(NSError *)error;
```
Method nativeAdLoader:didLoadNativeAds return array of native ad. You also call loadAdWithType:capacity several times to get more native ad.
```objective-c
- (void)nativeAdLoader:(APDNativeAdLoader *)loader didLoadNativeAds:(NSArray <APDNativeAd *>*)nativeAds{
     [_nativeAdLoader loadAdWithType:APDNativeAdTypeAuto capacity:CAPACITY_COUNT];
     //Do you staff here
}
```
## Appodeal native ad structure

Appodeal native ad contains next fields:

|   |   |   |
|---|---|---|
| NSString *title; | required field | title of ads |
| NSString *subtitle | unrequired field| | subtitle of ads |
| NSString *descriptionText | unrequired field | description of ads |
| NSString *callToActionText | required field | call to action text|
| NSString *contentRating | unrequited field | content rating |
| NSNumber *starRating | unrequired field | means of star rating |
| APDImage *mainImage | contains image size and url, unrequired field | image |
| APDImage *iconImage | contains icon size and url, required field | icon |

## Using native media view

APDNativeAd provides video ads. You can show it with APDMediaView. That object created with native ad and rootViewController. Instance of APDMediaView show image from native ad as placeholder. After this you can set boolean flags to mediaView: skippable and muted. When video will be ready mediaView show watch button. When user tap on button video start to play. This video can be skipped after 5 seconds. When video completed media view show image.

```objective-c
- (void)nativeAdLoader:(APDNativeAdLoader *)loader didLoadNativeAds:(NSArray <APDNativeAd *>*)nativeAds {

    YourNaiveView * nativeView = [[YourNaiveView alloc] initWithFrame:YourNativeFrame];
    APDNativeAd * nativeAd = [nativeAds firstObject];
    APDMediaView * mediaView = [[APDMediaView alloc] initWithFrame:MediaViewFrame];
    [mediaView setNativeAd:nativeAd rootViewController:self];

    mediaView.muted = NO;
    mediaView.skippable = YES;
        
    [nativeView addSubview:mediaView];
}
```
## Using native media view callbacks

```objective-c
@interface YourViewController () <APDMediaViewDelegate>

@end

@implementation YourViewController

- (void)nativeAdLoader:(APDNativeAdLoader *)loader didLoadNativeAds:(NSArray <APDNativeAd *>*)nativeAds {

    YourNaiveView * nativeView = [[YourNaiveView alloc] initWithFrame:YourNativeFrame];
    APDNativeAd * nativeAd = [nativeAds firstObject];
    APDMediaView * mediaView = [[APDMediaView alloc] initWithFrame:MediaViewFrame];
    [mediaView setNativeAd:nativeAd rootViewController:self];

    mediaView.muted = NO;
    mediaView.skippable = YES;
    mediaView.delegate = self;
        
    [nativeView addSubview:mediaView];
}

 #pragma mark - APDMediaViewDelegate

// Call when video start playing
- (void)mediaViewStartPlaying:(APDMediaView *)mediaView{
}

// Call when video finsih playing
- (void)mediaViewFinishPlaying:(APDMediaView *)mediaView videoWasSkipped:(BOOL)wasSkipped{
}

// Call wnen media view present fullscreen
// If type APDMediaViewTypeIcon -mediaViewStartPlaying: call firstly!
- (void)mediaViewDidPresentFullScreen:(APDMediaView *)mediaView{


// Call wnen media view dismiss fullscreen
- (void)mediaViewDidDismissFullScreen:(APDMediaView *)mediaView{
}

```

## Appodeal Ad Choices View

Most of ads networks require to use daa privacy view in native ad. You should add it to your native view hierarchy. Ad choices view mustn't overlap any assets or be overlapped by any assets. Size of this icon should be 24x24 or more. If this element not requier by networks ad choices view return nil. 

```objective-c
@interface YourViewController ()

@end

@implementation YourViewController

- (void)nativeAdLoader:(APDNativeAdLoader *)loader didLoadNativeAds:(NSArray <APDNativeAd *>*)nativeAds{

    YourNaiveView * nativeView = [[YourNaiveView alloc] initWithFrame: YourNaiveFrame];
    APDNativeAd * nativeAd = [nativeAds firstObject];
    UIView * adChoicesView = nativeAd.adChoicesView;
    [adChoicesView setFrame:CGRectMake(0,0,24,24)];
    [nativeView addSubview:adChoicesView];
}
```

You also can use your own view to display native ad. When you do this don’t forget to call attachToView method.
```objective-c
[_ad attachToView: customView viewController:self];
```
And implement detachFromView method in case you change view for appodeal native ads:
```objective-c
[_ad detachFromView];
```

**Important:** If you use placer you don't need to do this.


## Show native ads by usage collection placer

If you want to use collection placer you should add APDNativeAdRenderView.h and APDCollectionViewPlacer.h in your view controller: 

You should delegate APDCollectionViewPlacerDataSource, add APDCollectionViewPlacer object and initialize with yourCollectionView.

```objective-c

@interface YourViewController () <APDCollectionViewPlacerDataSource, UICollectionViewDataSource, UICollectionViewDelegate, UICollectionViewDelegateFlowLayout>

@property (nonatomic, strong) APDCollectionViewPlacer * adPlacer;

@end

@implementation YourViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.adPlacer = [[APDCollectionViewPlacer alloc] initWithCollectionView:YOUR_COLLECTION_VIEW
                                                             viewController:self
                                                                 dataSource:self];   
}
```

If you want to ignore the setting of ad from the network: enable ignoreNetworkPlacerSettings APDCollectionViewPlacer object property and set your own ad with method setDefaultPostions:withDefaultRepeatingInterval:forAdType:

```objective-c

@implementation YourViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.adPlacer = [[APDCollectionViewPlacer alloc] initWithCollectionView:YOUR_COLLECTION_VIEW
                                                             viewController:self
                                                                 dataSource:self];
    self.adPlacer.ignoreNetworkPlacerSettings = YES;
    [self.adPlacer setDefaultPostions:@[[NSIndexPath indexPathForRow:2 inSection:0]]
         withDefaultRepeatingInterval:4
                            forAdType:APDAdTypeNativeAd];
    
}
```

To display ad should be returned UIView responding protocols <APDNativeAdRenderView> in APDCollectionViewPlacerDataSource delegate methods viewForPlacer:

```objective-c

@implementation YourViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.adPlacer = [[APDCollectionViewPlacer alloc] initWithCollectionView:YOUR_COLLECTION_VIEW
                                                             viewController:self
                                                                 dataSource:self];
    self.adPlacer.ignoreNetworkPlacerSettings = YES;
    [self.adPlacer setDefaultPostions:@[[NSIndexPath indexPathForRow:2 inSection:0]]
         withDefaultRepeatingInterval:4
                            forAdType:APDAdTypeNativeAd];
    
}

#pragma mark --- APDCollectionViewPlacerDataSource

- (UIView<APDNativeAdRenderView> *)viewForPlacer:(APDCollectionViewPlacer *)placer {
    CGFloat width = YourNativeAdWidth;
    CGFloat heigth = YourNativeAdHeight;
    YourNativeViewClass * nativeView = [[YourNativeViewClass alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];
    return nativeView;
}

``` 

In your custom view class should contain the required elements of ad and their placement on view

```objective-c

.h file

@interface YourCustomViewClass : UIView <APDNativeAdRenderView>
@end

.m file

@interface YourCustomViewClass ()

@property (nonatomic, strong) UILabel* titleLabel;
@property (nonatomic, strong) UILabel* descriptionLabel;
@property (nonatomic, strong) UILabel* callToActionLabel;
@property (nonatomic, strong) APDMediaView * mediaView;

@end

@implementation YourCustomViewClass

- (instancetype) initWithFrame:(CGRect)frame {
    self = [super initWithFrame:frame];
    if (self) {
       self.mediaView = [[APDMediaView alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];
       self.callToActionLabel = [[UILabel alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];
       self.titleLabel = [[UILabel alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];
       self.descriptionLabel = [[UILabel alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];

       [self addSubview:self.mediaView];
       [self addSubview:self.callToActionLabel];
       [self addSubview:self.titleLabel];
       [self addSubview:self.descriptionLabel];
    }
    return self;
}

```

For start loading ad is necessary to call the method fillCollectionView

```objective-c

- (void)viewWillAppear:(BOOL)animated {
    [_adPlacer fillCollectionView];
}

``` 

A list of methods that must be called with a prefix apd_ instead of the standard methods 

- (void)apd_reloadData;

- (void)apd_insertItemsAtIndexPaths:(NSArray *)indexPaths;

- (void)apd_deleteItemsAtIndexPaths:(NSArray *)indexPaths;

- (void)apd_reloadItemsAtIndexPaths:(NSArray *)indexPaths;

- (void)apd_moveItemAtIndexPath:(NSIndexPath *)indexPath toIndexPath:(NSIndexPath *)newIndexPath;

- (void)apd_insertSections:(NSIndexSet *)sections;

- (void)apd_deleteSections:(NSIndexSet *)sections;

- (void)apd_reloadSections:(NSIndexSet *)sections;

- (void)apd_moveSection:(NSInteger)section toSection:(NSInteger)newSection;

- (UICollectionViewCell *)apd_cellForItemAtIndexPath:(NSIndexPath *)indexPath;

- (id)apd_dequeueReusableCellWithReuseIdentifier:(NSString *)identifier forIndexPath:(NSIndexPath*)indexPath;

- (void)apd_deselectItemAtIndexPath:(NSIndexPath *)indexPath animated:(BOOL)animated;

- (NSIndexPath *)apd_indexPathForCell:(UICollectionViewCell *)cell;

- (NSIndexPath *)apd_indexPathForItemAtPoint:(CGPoint)point;

- (NSArray *)apd_indexPathsForSelectedItems;

- (NSArray *)apd_indexPathsForVisibleItems;

- (UICollectionViewLayoutAttributes *)apd_layoutAttributesForItemAtIndexPath:(NSIndexPath *)indexPath;

- (void)apd_scrollToItemAtIndexPath:(NSIndexPath *)indexPath atScrollPosition:(UICollectionViewScrollPosition)scrollPosition animated:(BOOL)animated;

- (void)apd_selectItemAtIndexPath:(NSIndexPath *)indexPath animated:(BOOL)animated scrollPosition:(UICollectionViewScrollPosition)scrollPosition;

- (NSArray *)apd_visibleCells;

## Show native ads by usage table view placer

If you want to use table placer you should add APDNativeAdRenderView.h and APDTableViewAdPlacer.h in your view controller: 

You should delegate APDTableViewAdPlacerDataSource, add APDTableViewAdPlacer object and initialize with yourTableView.

```objective-c

@interface YourViewController () <APDTableViewAdPlacerDataSource, UITableViewDelegate, UITableViewDataSource>

@property (nonatomic, strong) APDTableViewAdPlacer * adPlacer;

@end

@implementation YourViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.adPlacer = [[APDTableViewAdPlacer alloc] initWithTableView:YOUR_TABLE_VIEW
                                                     viewController:self
                                                         dataSource:self];   
}
```

If you want to ignore the setting of ad from the network: enable ignoreNetworkPlacerSettings APDTableViewAdPlacer object property and set your own ad with method setDefaultPostions:withDefaultRepeatingInterval:forAdType:

```objective-c

@implementation YourViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.adPlacer = [[APDTableViewAdPlacer alloc] initWithTableView:YOUR_TABLE_VIEW
                                                     viewController:self
                                                         dataSource:self];
    self.adPlacer.ignoreNetworkPlacerSettings = YES;
    [self.adPlacer setDefaultPostions:@[[NSIndexPath indexPathForRow:2 inSection:0]]
         withDefaultRepeatingInterval:4
                            forAdType:APDAdTypeNativeAd];
    
}
```

To display ad should be returned UIView responding protocols <APDNativeAdRenderView> in APDTableViewAdPlacerDataSource delegate methods viewForPlacer:

```objective-c

@implementation YourViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.adPlacer = [[APDTableViewAdPlacer alloc] initWithTableView:YOUR_TABLE_VIEW
                                                     viewController:self
                                                         dataSource:self];
    self.adPlacer.ignoreNetworkPlacerSettings = YES;
    [self.adPlacer setDefaultPostions:@[[NSIndexPath indexPathForRow:2 inSection:0]]
         withDefaultRepeatingInterval:4
                            forAdType:APDAdTypeNativeAd];
    
}

#pragma mark --- APDTableViewAdPlacerDataSource

- (UIView<APDNativeAdRenderView> *)viewForPlacer:(APDTableViewAdPlacer *)placer {
    if (!_nativeView) {
        CGFloat width = YourNativeViewWidth;
        CGFloat height = YourNativeViewHeiht;
        APDNativeView * nativeView = [[APDNativeView alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];
        _nativeView = nativeView;
    }
   
    return _nativeView;
}

``` 

In your custom view class should contain the required elements of ad and their placement on view

```objective-c

.h file

@interface YourCustomViewClass : UIView <APDNativeAdRenderView>
@end

.m file

@interface YourCustomViewClass ()

@property (nonatomic, strong) UILabel* titleLabel;
@property (nonatomic, strong) UILabel* descriptionLabel;
@property (nonatomic, strong) UILabel* callToActionLabel;
@property (nonatomic, strong) APDMediaView * mediaView;

@end

@implementation YourCustomViewClass

- (instancetype) initWithFrame:(CGRect)frame {
    self = [super initWithFrame:frame];
    if (self) {
       self.mediaView = [[APDMediaView alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];
       self.callToActionLabel = [[UILabel alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];
       self.titleLabel = [[UILabel alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];
       self.descriptionLabel = [[UILabel alloc] initWithFrame:CGRectMake(0, 0, width, heigth)];

       [self addSubview:self.mediaView];
       [self addSubview:self.callToActionLabel];
       [self addSubview:self.titleLabel];
       [self addSubview:self.descriptionLabel];
    }
    return self;
}

```

For start loading ad is necessary to call the method fillTable

```objective-c

- (void)viewWillAppear:(BOOL)animated {
    [_adPlacer fillTable];
}

``` 

A list of methods that must be called with a prefix apd_ instead of the standard methods 

- (void)apd_beginUpdates;

- (void)apd_endUpdates;

- (void)apd_reloadData;

- (void)apd_insertRowsAtIndexPaths:(NSArray *)indexPaths withRowAnimation:(UITableViewRowAnimation)animation;

- (void)apd_deleteRowsAtIndexPaths:(NSArray *)indexPaths withRowAnimation:(UITableViewRowAnimation)animation;

- (void)apd_reloadRowsAtIndexPaths:(NSArray *)indexPaths withRowAnimation:(UITableViewRowAnimation)animation;

- (void)apd_moveRowAtIndexPath:(NSIndexPath *)indexPath toIndexPath:(NSIndexPath *)newIndexPath;

- (void)apd_insertSections:(NSIndexSet *)sections withRowAnimation:(UITableViewRowAnimation)animation;

- (void)apd_deleteSections:(NSIndexSet *)sections withRowAnimation:(UITableViewRowAnimation)animation;

- (void)apd_reloadSections:(NSIndexSet *)sections withRowAnimation:(UITableViewRowAnimation)animation;

- (void)apd_moveSection:(NSInteger)section toSection:(NSInteger)newSection;

- (UITableViewCell *)apd_cellForRowAtIndexPath:(NSIndexPath *)indexPath;

- (id)apd_dequeueReusableCellWithIdentifier:(NSString *)identifier forIndexPath:(NSIndexPath *)indexPath;

- (void)apd_deselectRowAtIndexPath:(NSIndexPath *)indexPath animated:(BOOL)animated;

- (NSIndexPath *)apd_indexPathForCell:(UITableViewCell *)cell;

- (NSIndexPath *)apd_indexPathForRowAtPoint:(CGPoint)point;

- (NSIndexPath *)apd_indexPathForSelectedRow;

- (NSArray *)apd_indexPathsForRowsInRect:(CGRect)rect;

- (NSArray *)apd_indexPathsForSelectedRows;

- (NSArray *)apd_indexPathsForVisibleRows;

- (CGRect)apd_rectForRowAtIndexPath:(NSIndexPath *)indexPath;

- (void)apd_scrollToRowAtIndexPath:(NSIndexPath *)indexPath atScrollPosition:(UITableViewScrollPosition)scrollPosition animated:(BOOL)animated;

- (void)apd_selectRowAtIndexPath:(NSIndexPath *)indexPath animated:(BOOL)animated scrollPosition:(UITableViewScrollPosition)scrollPosition;

- (NSArray *)apd_visibleCells;