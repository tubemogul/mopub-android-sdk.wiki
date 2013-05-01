# Conversion Tracking for Android

In order to properly measure the effectiveness of cross-promotions and direct-sold advertisements, you should implement conversion tracking.

The conversion tracking network event only happens once -- a file is stored on device so that the application doesn't make additional network calls on subsequent application loads.

## Basic implementation

In your main Activity class, place the following snippet in your onCreate() method:

```java
/** Called when the activity is first created. */
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    //.... other initialization

    // Conversion tracking call
    new MoPubConversionTracker().reportAppOpen(this);
}
```

The conversion tracking network event only happens once.  A preference variable is stored so that the application doesn't make additional network calls on later app starts.

## Advanced server-side implementation

If your application already reports installs to your own server, you can choose to use our server-side conversion tracking API instead of bundling this logic in your app. 

To ensure user privacy, we require that you hash the true device ID before sending it to MoPub. Below is a sample Python implementation that creates a MoPub-specific hash of the device identifier.

```python
import hashlib
def mp_udid(raw_udid):
     m = hashlib.sha1()
     m.update(raw_udid)
     hashed_udid = m.hexdigest().upper()
     return 'sha:'+hashed_udid

# e.g. mp_udid("FC5C225A89A3ABA67A58A49B6020AA07") => "sha:CF95DB7F559BD1FC1ACC842135E2CA536C14F8AE"
```

To verify that your implementation is correct, please call our test API at `http://ads.mopub.com/m/mpid?udid=<RAW_DEVICE_ID>`.

Then, whenever you want to us to track conversions for you, simply ping the URL `http://ads.mopub.com/m/open?v=5&id=<ANDROID_PACKAGE_ID>&udid=<SHA1_HASHED_DEVICE_ID>`.

An example: To report a conversion for the GaiaGPS Lite application (`https://market.android.com/details?id=com.trailbehind.android.gaiagps.lite`) with raw device ID `FC5C225A89A3ABA67A58A49B6020AA07`, the conversion URL would be `http://ads.mopub.com/m/open?v=5&id=com.trailbehind.android.gaiagps.lite&udid=sha:C1DD7436D4DFB48A7EF946FD6C987D9A356E51B5`

To maintain the accuracy of conversion data on our servers, please limit your conversion calls to one per unique UDID.