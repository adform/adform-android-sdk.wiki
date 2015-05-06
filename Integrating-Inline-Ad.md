## Basic AdformSDK Banner View implementation

### Preparing view in xml

To add a banner view, insert a view with a path of `com.adform.sdk.view.AdView`. For the view to load an ad, you need to:

* Define a master tag id by adding `mastertag_id`
* Define banner size by adding `ad_width` and `ad_height`. 

An example of view insert into a layout can be found below:

	<com.adform.sdk.view.AdView
	        android:id="@+id/custom_ad_view"
	        mastertag_id="111111"
	        ad_width="320"
	        ad_height="50"
	        android:layout_width="wrap_content"
	        android:layout_height="wrap_content"
	        android:gravity="center_horizontal" />


![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202014-11-20%2013.33.48.png)

### Preparing view in programmable code

For the SDK to work properly, a set of events ( **destroy**, **return**, **pause** ) should be provided from the Fragment/Activity. This can be done by doing these steps: 
	
1. Get created view instance

		adView = (AdView) view.findViewById(R.id.custom_ad_view);

2. Report **onDestroy**, **onResume**,**onPause** events to the view

        @Override
        protected void onDestroy() {
            super.onDestroy();
            adView.destroy();
        }
    
        @Override
        protected void onResume() {
            super.onResume();
            adView.onResume();
        }
    
        @Override
        protected void onPause() {
            super.onPause();
            adView.onPause();
        }

3. When ad is ready, use `loadAd()` to start loading.

		adView.loadAd();
	
	Because ad needs to be initialized before using this (`onResume()` must be called first), there are some cases that cant cover this. So to force ad loading, use `forceLoadAd()` instead.
	
		adView.forceLoadAd();

Note that master tag id and size parameters can be set from programmable code too.

* To set master tag you need to use 

		adView.setMasterTagId(111111);
		
Same goes for size parameters. 

* To set them, you can use class `AdSize`. 

		adView.setAdSize(new AdSize(320, 50));

![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202014-11-20%2015.52.59.png)

Thats it! You are ready to go.