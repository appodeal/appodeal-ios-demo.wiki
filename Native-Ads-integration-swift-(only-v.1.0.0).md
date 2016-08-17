# Native ads for iOS
A "Native Ad"  gives you the opportunity to design and control the mobile app ad exactly as you would like it. Using Native Ads, you can create an ad experience that perfectly fits your application's design, flow, content and functionality.

## Basic integration

Import the Appodeal in your view controller and add the following lines to the header file for each view in which you would like to show an ad.
```swift
import Appeal
class YourViewController: UIViewController {
   public var nativeAdLoader: APDNativeAdLoader!
}
```

Initialize Appodeal native ad loader object, you can do this in viewDidLoad method and call loadAd
```swift
override func viewDidLoad() {
        super.viewDidLoad()
        nativeAdLoader.loadAd(with: APDNativeAdType, capacity: CAPACITY)
    }
```

## Using NativeAd delegates

Set your view controller as a delegate so it is able to receive callbacks from the native ad loader.
Add the APDNativeAdLoaderDelegate to the header file
```swift
class YourViewController: UIViewController, APDNativeAdLoaderDelegate {
   public var nativeAdLoader: APDNativeAdLoader!
}
```
After your initialize appodeal native ad loader object set delegate:
```swift
override func viewDidLoad() {
        super.viewDidLoad()
        nativeAdLoader.delegate = self
        nativeAdLoader.loadAd(with: APDNativeAdType, capacity: CAPACITY)
    }
```
Impliment the following functions
```swift
public func nativeAdLoader(_ loader: APDNativeAdLoader!, didLoadNativeAds nativeAds: [AnyObject]!)
public func nativeAdLoader(_ loader: APDNativeAdLoader!, didFailToLoadWithError error: Error!)
```
Method nativeAdLoader:didLoadNativeAds return array of native ad. You also call loadAdWithType several times to get more native ad.
```swift
    func nativeAdLoader(_ loader: APDNativeAdLoader!, didLoadNativeAds nativeAds: [AnyObject]!) {
        nativeAdLoader.loadAd(with: APDNativeAdType, capacity: CAPACITY)
    }
```
## Appodeal native ad structure

Appodeal native ad contains next fields:

|   |   |   |
|---|---|---|
| title: NSString | required field | title of ads |
| subtitle: NSString | unrequired field| | subtitle of ads |
| descriptionText: NSString | unrequired field | description of ads |
| callToActionText: NSString | required field | call to action text|
| contentRating: NSString | unrequited field | content rating |
| starRating: NSNumber | unrequired field | means of star rating |
| mainImage: APDImage | contains image size and url, unrequired field | image |
| iconImage: APDImage | contains icon size and url, required field | icon |

## Using native media view

APDNativeAd provides video ads. You can show it with APDMediaView. That object created with native ad and rootViewController. Instance of APDMediaView show image from native ad as placeholder. After this you can set boolean flags to mediaView: skippable and muted. When video will be ready mediaView show watch button. When user tap on button video start to play. This video can be skipped after 5 seconds. When video completed media view show image.

```swift
func nativeAdLoader(_ loader: APDNativeAdLoader!, didLoadNativeAds nativeAds: [AnyObject]!) {
        var nativeView: UIView = UIView.init(frame: FRAME)
        var nativeAd:APDNativeAd = nativeAds.first!
        var mediaView = APDMediaView.init(frame: MediaViewFrame)
        mediaView.setNativeAd(nativeAd, self)
        
        mediaView.muted = false
        mediaView.skippable = true
        
        nativeView.addSubview(mediaView);        
}

```
## Using native media view callbacks

```swift
class ViewController: UIViewController, APDMediaViewDelegate {
func nativeAdLoader(_ loader: APDNativeAdLoader!, didLoadNativeAds nativeAds: [AnyObject]!) {
        var nativeView: UIView = UIView.init(frame: FRAME)
        var nativeAd:APDNativeAd = nativeAds.first!
        var mediaView = APDMediaView.init(frame: MediaViewFrame)
        mediaView.setNativeAd(nativeAd, self)
        
        mediaView.muted = false
        mediaView.skippable = true
        mediaView.delegate = self

        nativeView.addSubview(mediaView);        
}
    // Call when video start playing
    func mediaViewStartPlaying(_ mediaView: APDMediaView!){
    }
    
    // Call when video finsih playing
    optional public func mediaViewFinishPlaying(_ mediaView: APDMediaView!, videoWasSkipped wasSkipped: Bool)

    // Call wnen media view present fullscreen
    // If type APDMediaViewTypeIcon -mediaViewStartPlaying: call firstly!
    func mediaViewDidPresentFullScreen(_ mediaView: APDMediaView!) {
    }
    
    // Call wnen media view dismiss fullscreen
    optional public func mediaViewDidDismissFullScreen(_ mediaView: APDMediaView!) {
    }
}

```

## Appodeal Ad Choices View

Most of ads networks require to use daa privacy view in native ad. You should add it to your native view hierarchy. Ad choices view mustn't overlap any assets or be overlapped by any assets. Size of this icon should be 24x24 or more. If this element not requier by networks ad choices view return nil. 

```swift

func nativeAdLoader(_ loader: APDNativeAdLoader!, didLoadNativeAds nativeAds: [AnyObject]!) {
        var nativeView: UIView = UIView.init(frame: FRAME)
        var nativeAd:APDNativeAd = nativeAds.first!
        var adChoicesView: UIView = nativeAd.adChoicesView!;
       adChoicesView.frame = CGRect(x: 0, y: 0, width: 24, height: 24)
       nativeView.addSubview(adChoicesView)        
}

```

You also can use your own view to display native ad. When you do this don’t forget to call attachToView method.
```swift
_ad.attach(customView, self)
```
And implement detachFromView method in case you change view for appodeal native ads:
```swift
ad.detachFromView()
```

**Important:** If you use placer you don't need to do this.


## Show native ads by usage collection placer

If you want to use collection placer you should add APDNativeAdRenderView.h and APDCollectionViewPlacer.h in your view controller: 

You should delegate APDCollectionViewPlacerDataSource, add APDCollectionViewPlacer object and initialize with yourCollectionView.

```swift

class YOUR_ClASS: UIViewController, APDCollectionViewPlacerDataSource, UICollectionViewDataSource, UICollectionViewDelegate, UICollectionViewDelegateFlowLayout {
    
    public var adPlacer:APDCollectionViewPlacer!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        adPlacer = APDCollectionViewPlacer.init(collectionView: YOUR_COLLECTION, viewController: self, dataSource: self)
    }
}
```

If you want to ignore the setting of ad from the network: enable ignoreNetworkPlacerSettings APDCollectionViewPlacer object property and set your own ad with method setDefaultPostions:withDefaultRepeatingInterval:forAdType:

```swift
override func viewDidLoad() {
        super.viewDidLoad()
        
        adPlacer = APDCollectionViewPlacer.init(collectionView: YOUR_COLLECTION, viewController: self, dataSource: self)
        adPlacer.ignoreNetworkPlacerSettings = true
        adPlacer.setDefaultPostions([NSIndexPath.init(row: 2, section: 0)], withDefaultRepeatingInterval: 4, for: APDAdType)
    }
```

To display ad should be returned UIView responding protocols <APDNativeAdRenderView> in APDCollectionViewPlacerDataSource delegate methods viewForPlacer:

```swift

    public var adPlacer:APDCollectionViewPlacer!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        adPlacer = APDCollectionViewPlacer.init(collectionView: YOUR_COLLECTION, viewController: self, dataSource: self)
        adPlacer.ignoreNetworkPlacerSettings = true
        adPlacer.setDefaultPostions([NSIndexPath.init(row: 2, section: 0)], withDefaultRepeatingInterval: 4, for: APDAdType)
    }
    
    //MARK: APDCollectionViewPlacerDataSource
    func view(for placer: APDCollectionViewPlacer!) -> UIView! {
        var width:CGFloat = YourNativeAdWidth
        var heigth:CGFloat = YourNativeAdHeight
        var nativeView:YourNativeViewClass! = UIView.init(frame: CGRect.init(x: 0, y: 0, width: width, height: heigth))
        return nativeView;
    }
``` 

In your custom view class should contain the required elements of ad and their placement on view

```swift

class YOUR_CUSTOM_VIEW: UIView, APDNativeAdRenderView{
    
    var myTitleLabel:UILabel = UILabel.init(frame: CGRect.init(x: 0, y: 0, width: width, height: width))
    var myDescriptionLabel:UILabel = UILabel.init(frame: CGRect.init(x: 0, y: 0, width: width, height: width))
    var myCallToActionLabel:UILabel = UILabel.init(frame: CGRect.init(x: 0, y: 0, width: width, height: width))
    var myMediaView:APDMediaView! = APDMediaView.init(frame: CGRect.init(x: 0, y: 0, width: width, height: width))
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        self.addSubview(myTitleLabel)
        self.addSubview(myDescriptionLabel)
        self.addSubview(myCallToActionLabel)
        self.addSubview(myMediaView)
    }
    
    required init?(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    func titleLabel() -> UILabel! {
        return myTitleLabel
    }
    
     func descriptionLabel() -> UILabel! {
        return myDescriptionLabel
    }
    
     func callToActionLabel() -> UILabel! {
        return myCallToActionLabel
    }
    
      func mediaView() -> APDMediaView! {
        return myMediaView
    }
}

```

For start loading ad is necessary to call the method fillCollectionView

```swift

override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        adPlacer.fillCollectionView()
    }

``` 

A list of methods that must be called with a prefix apd_ instead of the standard methods 

public func apd_reloadData()

    
    public func apd_insertItems(atIndexPaths indexPaths: [AnyObject]!)

    
    public func apd_deleteItems(atIndexPaths indexPaths: [AnyObject]!)

    
    public func apd_reloadItems(atIndexPaths indexPaths: [AnyObject]!)

    
    public func apd_moveItem(at indexPath: IndexPath!, to newIndexPath: IndexPath!)

    
    public func apd_insertSections(_ sections: IndexSet!)

    
    public func apd_deleteSections(_ sections: IndexSet!)

    
    public func apd_reloadSections(_ sections: IndexSet!)

    
    public func apd_moveSection(_ section: Int, toSection newSection: Int)

    
    public func apd_cellForItem(at indexPath: IndexPath!) -> UICollectionViewCell!

    
    public func apd_dequeueReusableCell(withReuseIdentifier identifier: String!, for indexPath: IndexPath!) -> AnyObject!

    
    public func apd_deselectItem(at indexPath: IndexPath!, animated: Bool)

    
    public func apd_indexPath(for cell: UICollectionViewCell!) -> IndexPath!

    
    public func apd_indexPathForItem(at point: CGPoint) -> IndexPath!

    
    public func apd_indexPathsForSelectedItems() -> [AnyObject]!

    
    public func apd_indexPathsForVisibleItems() -> [AnyObject]!

    
    public func apd_layoutAttributesForItem(at indexPath: IndexPath!) -> UICollectionViewLayoutAttributes!

    
    public func apd_scrollToItem(at indexPath: IndexPath!, at scrollPosition: UICollectionViewScrollPosition, animated: Bool)

    
    public func apd_selectItem(at indexPath: IndexPath!, animated: Bool, scrollPosition: UICollectionViewScrollPosition)

    
    public func apd_visibleCells() -> [AnyObject]!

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