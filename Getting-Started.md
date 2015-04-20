# Getting Started

Adform brings brand advertising to the programmatic era at scale, making display advertising simple, relevant and rewarding!

## 1. General Info

* AdformSDK runs on Android 4.0, so created project version should be 4.0 and above.

![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202014-11-20%2012.50.06.png)

* The instructions described here are done on Android studio. These instructions should also be compatible with Intelli J.

## 2. Setting up library dependencies

* To add a library to the dependencies, first we need to specify repository location. This can be done by editing `build.gradle` file and by inserting snippet (specified below) right above the `android` configuration group. 

	    ...
		repositories {
    		maven { url "https://github.com/adform/adform-android-sdk/raw/master/releases/" }
		}
        ...


* Then in the dependency group we need to specify that we will be using `AdformSdk`, and also add `Google Play` services.
		
	    ...
        dependencies {
		    compile 'com.google.android.gms:play-services:6.5.87'
			compile 'com.adform.advertising.sdk:advertising-sdk:1.0.2'
        }
        ...
        
* How to add Google Play Services to Your Project please follow these instructions: https://developer.android.com/google/play-services/setup.html#Setup

![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202015-01-15%2018.15.59.png)

## 3. Extend Application class

For the SDK to work properly, you need to extend a default or use already created  `Application` class and add two steps.

* Initialize service by adding `adService = AdApplicationService.init();`
* Implement `AdApplicationService.ServiceListener` interface.

![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202014-11-20%2013.24.09.png)

## 4. Update AndroidManifest.xml

Update `AndroidManifest.xml` with additional information.

* Add internet reachability and external storage permissions. This can be done by inserting snippet shown below between the `<manifest></manifest>` tags.

        <uses-permission android:name="android.permission.INTERNET" />
        <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
        <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
        <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
		    
* The SDK needs an additional window to display its various states. To do that, insert snippet shown below between `<application></application>` tags.

		<activity
                android:theme="@android:style/Theme.Translucent.NoTitleBar"
                android:name="com.adform.sdk.activities.AdActivity" android:configChanges="orientation|keyboard|keyboardHidden|screenSize|screenLayout|uiMode"/>

* Sign app to use earlier created application class by adding `android:name=".DemoApplication"` in `<application>` properties.

        <application
            android:name=".DemoApplication"...      
        
![alt tag](https://github.com/adform/adform-android-sdk/blob/master/img/Screenshot%202014-11-20%2013.24.22.png)

And you're set!