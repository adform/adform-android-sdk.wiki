### ListView implementation

For more complicated implementation like ListView, a view should always have a **unique ID** and a flag indicating that it is loaded from listview. This should be done like in example below:

	<com.adform.sdk.view.AdView
			android:id="@+id/custom_ad_view"
			android:layout_width="wrap_content"
			android:layout_height="wrap_content"
			ad_width="320"
			ad_height="50"
            mastertag_id="3987056"
            listview_item="true"
			/>

When implementing an ad into ListView you should **NOT** pass in events such as `onReturn`, `onPause`, `destroy` like in normal view.