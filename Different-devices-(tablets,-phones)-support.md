### Adding support for different devices (tablets, phones)

The easiest way to add support for tablet and phone devices is to import different xml's for both screen types. To do that, in addition to default layout, add an xml layout for larger screen type, for e.g.  add a folder `layout-sw600dp` that targets tablet devices with smallest screen of 600dp and add an xml layout with different banner size to it.

        <com.adform.sdk.view.AdView
            android:id="@+id/ad_view"
            mastertag_id="111111"
            ad_width="728"
            ad_height="90"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />
 

For more information use the link below.
http://developer.android.com/guide/practices/screens_support.html

![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202014-11-24%2011.25.41.png)