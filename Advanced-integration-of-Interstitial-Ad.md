
### Changing page change limit

By using `setMaxPageChange(int)` you can change the page change limit, when ad should be shown. 

### Using ViewPager overriden events

For the `AdInterstitial` to work properly, it uses some listeners that are hooked on the `ViewPager`. 

Used listeners: 

* `setOnTouchListener(View.OnTouchListener)`
* `setOnPageChangeListener(ViewPager.OnPageChangeListener)`

If your implementations needs these listeners, you need to declare in the `AdInterstitial` that you will be doing the internal implementation by using:

* setOverridePagerPageChangeListener(boolean)
* setOverridePagerTouchEvent(boolean)

And for the `AdInterstitial` to **continue working**, you need to invoke its event manually. These events are `onPagerTouchEvent(MotionEvent)` and `increaseShownPageCount()`. 

```java

pager.setOnTouchListener(new View.OnTouchListener() {
    @Override
    public boolean onTouch(View v, MotionEvent event) {
        adInterstitial.onPagerTouchEvent(event);
        return adInterstitial.isAdReady();
    }
});
    
pager.setOnPageChangeListener(new ViewPager.OnPageChangeListener() {
    @Override
    public void onPageScrolled(int position, float positionOffset, int positionOffsetPixels) { }

    @Override
    public void onPageSelected(int position) {
        adInterstitial.increaseShownPageCount();
    }

    @Override
    public void onPageScrollStateChanged(int state) { }
});
    
```
