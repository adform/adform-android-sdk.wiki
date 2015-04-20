### Fallback support
		
The most common case to replace SDK with fallback image in case of failure is to add view into container.

![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202014-11-20%2016.20.01.png)

And change container background whenever there is a failure when loading an ad.

![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202014-11-20%2016.21.33.png)

And the result will be image fallback:

![alt tag](http://37.157.0.44/mobilesdk/help/images/page_10_1.png)

### Adding additional event listeners

There are more events that can be received when implementing `AdStateListener` interface.
At the moment, only `onAdVisibilityChange` event can be captured, but in the future there will be additional events:

* onAdStateChange
* onAdSizeChange
* onAdPlacementChange
* onCurrentPositionChange

Implementing `AdStateListener` is similar to implementing basic listeners. We declare that class answers to `AdStateListener` interface...

	public class DemoFragment1 extends Fragment implements AdStateListener...

...implements its events...

    @Override
    public void onAdVisibilityChange(boolean isVisible) {
        // Ad view visibility changed event
    }

...and lastly bind the Ad view to the interface listener

	adView.setStateListener(this);