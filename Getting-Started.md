
## 1. General Info

* AdformSDK runs on Android 4.0, so created project version should be 4.0 and above.

![alt tag](https://raw.githubusercontent.com/wiki/adform/adform-android-sdk/img/Screenshot%202014-11-20%2012.50.06.png)

* The instructions described here are done on Android studio. These instructions should also be compatible with Intelli J.


## 2. Setting up libraries

Importing library can be achieved in two ways - manually and using maven repository. Its easier to use maven repository, though manual import may be used when specific version is needed.

### 2.1 Using maven repository


* To add a library to the dependencies, first we need to specify repository location. This can be done by editing `build.gradle` file and by inserting snippet (specified below) right above the `android` configuration group. 

	    ...
		repositories {
    		maven { url "https://github.com/adform/adform-android-sdk/raw/master/releases/" }
		}
        ...


* Then in the dependency group we need to specify that we will be using `AdformSdk`, and also add `Google Play` services.
		
	    ...
        dependencies {
        	...
			implementation 'com.adform.advertising.sdk:advertising-sdk:2.15.0@aar'
			...
        }
        ...
        
### 2.2 Manual import


* Download project library `adform_advertising_sdk-[version].aar` latest version.
* Insert library into your project.

![alt tag](https://raw.githubusercontent.com/wiki/adform/adform-android-sdk/img/Screenshot%202014-11-20%2012.52.22.png)

* Right click it and hit `Add as Library...`

![alt tag](https://raw.githubusercontent.com/wiki/adform/adform-android-sdk/img/Screenshot%202014-11-20%2012.55.11.png)

* Make sure it is loaded with gradle

	    ...
        dependencies {
        	...
			implementation 'com.adform.advertising.sdk:adform_advertising_sdk:2.15.0@aar'
			...
        }
        ...
        
## 3. Set up Google Play and Adform SDK

* By default, AdformSdk needs `Google Play` services, so if your project does not have it already, please insert it.

	    dependencies {
	    	...
    	    implementation 'com.google.android.gms:play-services-ads:18.2.0'
    	    ...
	    }

#### Sample build.gradle:

```gradle

apply plugin: 'com.android.application'

// This can be used if using maven repository to include library
// repositories {
//      maven { url "https://github.com/adform/adform-android-sdk/raw/master/releases/" }
// }

android {
    compileSdkVersion 20
    buildToolsVersion "19.1.0"

    defaultConfig {
        applicationId "com.adform.adformdemo"
        minSdkVersion 14
        targetSdkVersion 20
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.google.android.gms:play-services-ads:18.2.0'
    implementation 'com.adform.advertising.sdk:adform_advertising_sdk:2.15.0@aar'

    // This is used if using maven repository
    // implementation 'com.adform.advertising.sdk:advertising-sdk:2.15.0@aar'

}


```

* For more infromation how to add Google Play Services to your project please follow these instructions: https://developer.android.com/google/play-services/setup.html#Setup

## 4. Extend Application class

For the SDK to work properly, you need to extend a default or use already created  `Application` class and add two steps.

* Initialize service by adding `adService = AdApplicationService.init();`
* Implement `AdApplicationService.ServiceListener` interface.

#### Sample Application class

```java

public class DemoApplication extends Application implements AdApplicationService.ServiceListener {

    private AdApplicationService adService;

    @Override
    public void onCreate() {
        super.onCreate();
        // [mandatory] Initializes application service
        adService = AdApplicationService.init();
    }

    // [mandatory] A mandatory method for the SDK to work properly
    @Override
    public AdApplicationService getAdService() {
        return adService;
    }
}

```

## 5. Update AndroidManifest.xml

Update `AndroidManifest.xml` with additional information.

* Add proper permissions for the sdk to work properly. This can be done by inserting snippet shown below between the `<manifest></manifest>` tags.

```xml

<!--[mandatory] Base permissions that are used in sdk-->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<!--[optional] This is needed for additional information to be sent when collecting data-->
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<!--[optional] This is needed for additional information to be sent when collecting data-->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<!--[optional] This is needed when location data is used in ad requests-->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-feature android:name="android.hardware.location.gps" android:required="false" />
```

* The SDK needs an additional window to display its various states. To do that, insert snippet shown below between `<application></application>` tags.

```xml

<activity
        android:theme="@android:style/Theme.Translucent.NoTitleBar"
        android:name="com.adform.sdk.activities.AdActivity" android:configChanges="orientation|keyboard|keyboardHidden|screenSize|screenLayout|uiMode"/>
<activity
        android:name="com.adform.sdk.activities.AdformBrowserActivity"
        android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
        android:theme="@android:style/Theme.NoTitleBar"/>                 
```
* The SDK still uses Apache HTTP Legacy library, so you must include the following declaration within the <application> element of AndroidManifest.xml

```xml
<uses-library android:name="org.apache.http.legacy" android:required="false" />
```

* Sign app to use earlier created application class by adding `android:name=".DemoApplication"` in `<application>` properties.

```xml

<application
    android:name=".DemoApplication"...      

```
        
#### Sample AndroidManifest.xml:

```xml
   
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.adform.adformdemo" >

    <!--Permissions that are used in AdformSDK-->

    <!--[mandatory] Base permissions that are used in sdk-->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <!--[optional] This is needed for additional information to be sent when collecting data-->
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <!--[optional] This is needed for additional information to be sent when collecting data-->
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <!--[optional] This is needed when location data is used in ad requests-->
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>

    <!--[mandatory] 'android:name=".DemoApplication"' must be set to the extended Application class with SDK implementation-->
    <application
        android:name=".DemoApplication"
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme">
        <activity
            android:name=".SampleActivity"
            android:label="@string/app_name">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!--[mandatory] Must be set for the SDK to work properly -->
        <activity
            android:name="com.adform.sdk.activities.AdActivity"
            android:configChanges="orientation|keyboard|keyboardHidden|screenSize|screenLayout|uiMode"
            android:theme="@android:style/Theme.Translucent.NoTitleBar" />
            <activity
            android:name="com.adform.sdk.activities.AdformBrowserActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
            android:theme="@android:style/Theme.NoTitleBar"/>     

        <uses-library android:name="org.apache.http.legacy" android:required="false" />

    </application>

</manifest>

        
```

## 6. Proguard(optional)

If you use Proguard in your project, in order to prevent ProGuard from stripping away needed classes or class members, add a keep options to your ProGuard config:

    -keepclassmembers class * {
        @android.webkit.JavascriptInterface <methods>;
    }

    -keepattributes JavascriptInterface
  
And you're set!
