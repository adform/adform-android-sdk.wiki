## Basic interstitial implementation

To load an interstitial ad, a `AdViewInterstitial` class should be used. Before loading an interstitial ad, first it must be initialized.

	AdViewInterstitial adLoader = AdViewInterstitial.createInstance(getActivity());
		
Then you should define master a master tag id. 
		
    adLoader.setMasterTagId(123456);
    
This class has two methods that can be used to display an interstitial: 

* loadAd() - used to load an ad, and store its contents into memory for later quick use. This is useful if an ad has lots of resources to load. 
* showAd() - used for showing an ad. If the ad is not loaded, it loads internally and displays it as soon as the ad is loaded.

You can find an example below how these functions are used with simple button events.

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

Like in normal view, interstitial also has events that need to be called from outside. Those events are `destroy`, `saveInstanceState`, `restoreInstanceState`.

* **destroy** should be called in its similar method `onDestroy`.

	    @Override
    	public void onDestroy() {
        	adLoader.destroy();
        	super.onDestroy();
    	}

* **saveInstanceState** should be called in `onSaveInstanceState`.
    
	    @Override
    	public void onSaveInstanceState(Bundle outState) {
        	super.onSaveInstanceState(outState);
        	adLoader.saveInstanceState(outState);
    	}

* **restoreInstanceState** should be called in whenever state is restored. Like in `onCreate` or `onActivityCreated` methods, that has a parameter of savedInstanceState.

    	@Override
    	public void onCreate(Bundle savedInstanceState) {
        	super.onCreate(savedInstanceState);
        	adLoader = AdViewInterstitial.createInstance(getActivity());
        	adLoader.restoreInstanceState(savedInstanceState);
    	}
    
## Advanced interstitial implementation

An `AdViewInterstitial` has more advanced features such as instance saving, loading into a view, and its callback event listeners. These features are an addition to the basic implementation.

### Using animation

Interstitial Ad can be shown with/without an animation by providing `useAnimation` flag. This can be done by using `setUseAnimation(boolean);` 

### Callback listeners

To get ad loader state `setListener(AdViewInterstitial.InterstitialLoaderListener)` should be used to get events when loading has succeeded/failed.

    adLoader.setListener(new InterstitialAdLoader.InterstitialLoaderListener() {
        @Override
        public void onInterstitialLoadError(String error) {
			// Error event implementation
        }

        @Override
        public void onInterstitialLoadSuccess() {
			// Success event implementation
        }
    });
    