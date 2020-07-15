### GDPR

By default Adform Advertising SDK will check CMP settings and use that information. More information about this [here](https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework/blob/master/Mobile%20In-App%20Consent%20APIs%20v1.0%20Final.md)

It is possible to set GDPR and GDPR consent manually. You need to use `setGdpr(boolean)` and `setGdprConsent(consent)` methods. For Gdpr consent you need to set base64-encoded string.

Example:

```java
AdformSDK.setGdpr(true);
AdformSDK.setGdprConsent(Base64.encodeToString("GgdprConsent".getBytes(), Base64.NO_WRAP));
```
### US policy

You can use this method to manually set the US Privacy value. This value is not persisted between app launches. You can pass in null to clear a previously set value.

Example:

```java
AdformSDK.setUSPrivacy("1---");
```
