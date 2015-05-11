
`AdHesion`'s implementation is similar to `AdInline`. Its the same wrapped view, but has additional parameter - `AdPositionType`, which defines the position it should align to, for ex.: top, bottom.

### Preparing view in xml

To add a banner view, insert a view with a path of `com.adform.sdk.pub.views.AdHesion`. For the view to load an ad, you need to:

* Define a master tag id by adding `mastertag_id`
* Define banner size by adding `ad_width` and `ad_height`. 

An example of view insert into a layout can be found below:

```xml
   
<com.adform.sdk.pub.views.AdHesion
    android:id="@+id/ad_view"
    ad_height="50"
    ad_width="320"
    mastertag_id="111111"
    ad_position="top"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" />

```
        
You can also set `ad_position` as its values can be *top* or *bottom*.

### Preparing view in code

Like `AdInline`, a set of world events ( **destroy**, **return**, **pause** ) must be provided.
	
1) Get created view instance

```java

private AdHesion adHesion;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_adhesion);
    adHesion = (AdHesion) findViewById(R.id.view_ad_hesion);
}

```

2) Report **onDestroy**, **onResume**,**onPause** events to the view

```java

@Override
protected void onResume() {
    super.onResume();
    if (adHesion != null)
        adHesion.onResume();
}

@Override
protected void onPause() {
    super.onPause();
    if (adHesion != null)
        adHesion.onPause();
}

@Override
protected void onDestroy() {
    super.onDestroy();
    if (adHesion != null)
        adHesion.destroy();
}
        
```

Note that `Fragment` has slightly different methods than `Activity`, so if you are implementing code on `Fragment`, it should be `public void onResume()`, `public void onPause()`, `public void onDestroy()`.

3) When ad is ready, use `loadAd()` to start loading.

```java

adInline.loadAd();
		
```
