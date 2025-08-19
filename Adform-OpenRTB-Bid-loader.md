
# 📘 Adform OpenRTB Bid Loader Integration Guide

This guide explains how to integrate and use the OpenRTBBidLoader in your Android project for loading native ads via OpenRTB protocol.

## Requirements

- Android API level 21+
- HeaderBiddingSDK integrated in your project

## 🚀 Integration Steps

#### 1. Add the Header Bidding SDK to Your Project

Maven/Gradle:

`repositories {
    maven { url "https://github.com/adform/adform-android-sdk/raw/master/releases/" }
}`

`implementation 'com.adform:adform-header-bidding-sdk:2.21.0'`

#### 2. Create an OpenRTB Request

The OpenRTBBidLoader requires an OpenRTB request object that specifies the ad request details:

```java  
// Create a native ad request  
OpenRTBRequest.Native nativeAd = new OpenRTBRequest.Native();  
OpenRTBRequest.NativeRequest nativeRequest = new OpenRTBRequest.NativeRequest();  
  
// Create assets for the native ad (e.g., main image)  
NativeRequestAsset mainImageAsset = new NativeRequestAsset();  
mainImageAsset.id = 0;  
mainImageAsset.required = 1; // 1 means required, 0 means optional  
mainImageAsset.img = new OpenRTBRequest.RequestImgAsset();  
mainImageAsset.img.hmin = 166; // Minimum height  
mainImageAsset.img.wmin = 200; // Minimum width  
mainImageAsset.img.type = 3;   // 3 means main image  
  
// Add the asset to the request  
nativeAd.request = nativeRequest;  
List<NativeRequestAsset> assets = new ArrayList<>();  
assets.add(mainImageAsset);  
nativeRequest.assets = assets;  
  
// Create an impression  
OpenRTBRequest.Imp imp = new OpenRTBRequest.Imp();  
imp.id = "1";  
imp.tagid = "1151535";  
imp.nativeAd = nativeAd;  
  
List<OpenRTBRequest.Imp> list = new ArrayList<>();  
list.add(imp);  
  
// Build the complete request  
OpenRTBRequest request = new OpenRTBRequest.Builder()  
 .setId("322a0c8ff399a7")
 .setImpression(list)
 .build(this);  
```  

#### 3. Create and Use the OpenRTBBidLoader

Once you have your request object, you can create an OpenRTBBidLoader and request an ad:

```java  
// Create the loader 
OpenRTBBidLoader loader = new OpenRTBBidLoader(context, request);  
  
// Set a listener to handle success and failure 
loader.setListener(new NativeAdListener() {  
	@Override  
	public void onSuccess(OpenRTBResponse openRTBResponse) {  
		// Handle the successful response   
	}  
  
	@Override  
	public void onFail(String errorMessage) {  
		 // Handle the failure   
		Log.e("OpenRTBBidLoader", "Failed to load ad: " + errorMessage);  
	}  
});  
loader.requestAd();
```  

## 🔧 Advanced Usage: Customizing Asset IDs

You can customize the asset IDs in your OpenRTB request to match your specific requirements:

```java  
// Title asset  
OpenRTBRequest.NativeRequestAsset assetTitle = new OpenRTBRequest.NativeRequestAsset();  
assetTitle.id = 1; // Custom ID for title  
assetTitle.required = 1;  
assetTitle.title = new OpenRTBRequest.RequestTitleAsset();  
assetTitle.title.len = 100;  
  
// Description asset  
OpenRTBRequest.NativeRequestAsset assetDescription = new OpenRTBRequest.NativeRequestAsset();  
assetDescription.id = 2; // Custom ID for description  
assetDescription.required = 0;  
assetDescription.data = new OpenRTBRequest.RequestDataAsset();  
assetDescription.data.type = 2; // 2 means description  
  
// Add all assets to the request  
List<OpenRTBRequest.NativeRequestAsset> assets = new ArrayList<>();  
assets.add(assetTitle);  
assets.add(assetDescription);  
// Add other assets...  
nativeRequest.assets = assets;  
```
