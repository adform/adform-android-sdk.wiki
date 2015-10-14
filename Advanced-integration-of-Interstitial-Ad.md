
### Changing page change limit

By using `setMaxPageChange(int)` you can change the page change limit, when ad should be shown. 

### Using ViewPager overriden events

For the `AdInterstitial` to work properly, we need to provide additional data for it to work properly. Such data is provided from the ViewPager class.

#### Manually indicate page change

By default, `AdInterstitial` class will automatically change page change count by using `ViewPager.OnPageChangeListener` class.

If your implementation needs this listener, you need to declare in the `AdInterstitial` that you will be doing the internal implementation by hand. You can do this by: 

```java
// Indicates that page change is done by hand.
adInterstitial.setOverridePagerPageChangeListener(true);

// Implements change listener with manual page count increase.
pager.setOnPageChangeListener(new ViewPager.OnPageChangeListener() {
    @Override
    public void onPageScrolled(int position, float positionOffset, int positionOffsetPixels) { }

    @Override
    public void onPageSelected(int position) {
    	// Increase page count for the AdInterstitial
        adInterstitial.increaseShownPageCount();
    }

    @Override
    public void onPageScrollStateChanged(int state) { }
});
    
```
#### Manualy implement PageableAdHandler interface

For the `AdInterstitial` to work properly, it needs a ViewPager with `PageableAdHandler` interface. This is done automatically by using `BasicInterstitialPager` class instead of basic ViewPager. 

To implement such functionality yourself, you need to: 
	
* Extend ViewPager
* Implement PageableAdHandler interface
* Override initAdContainer(TouchHandler touchHandler)
* Add logic when to pass touch events to the *WebView* and when to pass them down the *AdInterstitial* class.

How to do all of this can be seen in the snippet below:

```java
public class BasicInterstitialPager extends ViewPager implements PageableAdHandler {

    TouchHandler touchHandler;

    public BasicInterstitialPager(Context context) {
        super(context);
    }

    public BasicInterstitialPager(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    @Override
    public boolean onInterceptTouchEvent(MotionEvent ev) {
        if (touchHandler == null)
            return super.onInterceptTouchEvent(ev);
        if (!touchHandler.isAdReady())
            return super.onInterceptTouchEvent(ev);
        return touchHandler.handleTouch(ev);
    }

    @Override
    public void initAdContainer(TouchHandler touchHandler) {
        this.touchHandler = touchHandler;
    }
}
```