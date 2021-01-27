To load an interstitial ad, an `AdOverlay` class should be used. Before loading an interstitial ad, first it must be initialized.

```java

AdOverlay adLoader = AdOverlay.createInstance(getActivity());

```
		
Then you should define master a master tag id. 

```java
		
private AdOverlay adOverlay;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_adoverlay);
    adOverlay = AdOverlay.createInstance(this);
}
    
```
    
This class has two methods that can be used to display an interstitial: 

* loadAd() - used to load an ad, and store its contents into memory for later quick use. This is useful if an ad has lots of resources to load. 
* showAd() - used for showing an ad. If the ad is not loaded, it loads internally and displays it as soon as the ad is loaded.

You can find an example below how these functions are used with simple button events.

```java

@Override
public void onClick(View v) {
    switch (v.getId()) {
        case R.id.load_button: {
            adLoader.loadAd();
            break;
        }
        case R.id.show_button: {
            adLoader.showAd();
            break;
        }
    }
}
    
```

Like in normal view, interstitial also has events that need to be called from outside. Those events are  `onResume`, `onPause`, `onSaveInstanceState`, `onRestoreInstanceState`, `destroy`. With these methods you assure that ad is loaded properly and its instance is saved and restored whenever device screen rotates.

```java

@Override
protected void onResume() {
    super.onResume();
    if (adOverlay != null)
        adOverlay.onResume();
}

@Override
protected void onPause() {
    super.onPause();
    if (adOverlay != null)
        adOverlay.onPause();
}

@Override
protected void onDestroy() {
    super.onDestroy();
    if (adOverlay != null)
        adOverlay.destroy();
}


@Override
public void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    if (adOverlay != null)
        adOverlay.onSaveInstanceState(outState);
}

@Override
protected void onRestoreInstanceState(Bundle savedInstanceState) {
    super.onRestoreInstanceState(savedInstanceState);
    if (adOverlay != null)
        adOverlay.onRestoreInstanceState(savedInstanceState);
}
    
```
    
Note that `Fragment` has slightly different methods than `Activity`, so if you are implementing code on `Fragment`, it should be `public void onResume()`, `public void onPause()`, `public void onDestroy()`, `public void onSaveInstanceState(Bundle outState)`, `public void onViewStateRestored(Bundle savedInstanceState)`.

### Custom ad size

* To set ad size you can use

```java

adOverlay.setAdSize(new AdSize(320, 480));
```

 * If you want to support multiple ad sizes at the same placement without setting them, you could use additional dimensions feature.

```java

adOverlay.setEnabledAdditionalDimensions(true);
```


* In order to set multiple ad sizes you can use

```java

adOverlay.setSupportedAdSizes(new AdSize(320, 480), new AdSize(300, 300));
```
