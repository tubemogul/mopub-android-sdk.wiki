# Interstitial Integration for Android

Interstitial ads are shown by instantiating a `MoPubInterstitial` object, registering your activity as an `InterstitialAdListener`, prefetching an ad, and then showing it if the prefetch was successful. For a complete example, check out the [[mopub-sample|https://github.com/mopub/mopub-android-sdk/tree/master/mopub-sample]].  

## Basic integration
#### 1. Add the source files to your project

See the instructions on integrating the mopub-sdk library project: [[Getting Started]].

#### 2. Modify your AndroidManifest.xml file

Declare `com.mopub.mobileads.MoPubActivity`, `com.mopub.mobileads.MraidActivity`, and `com.mopub.mobileads.MraidBrowser` in your manifest.

```xml
<activity android:name="com.mopub.mobileads.MoPubActivity" android:configChanges="keyboardHidden|orientation"/>
<activity android:name="com.mopub.mobileads.MraidActivity" android:configChanges="keyboardHidden|orientation"/>
<activity android:name="com.mopub.mobileads.MraidBrowser" android:configChanges="keyboardHidden|orientation"/>
```

Add the following permissions.

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```
`ACCESS_NETWORK_STATE` is needed for the SDK to detect network reachability.
`ACCESS_COARSE_LOCATION` or `ACCESS_FINE_LOCATION` are only needed if you want the device to automatically send the user's location for targeting. 

#### 3. Create the interstitial ad and display it
In your Activity class (the one from which you want to show the ad), declare a `MoPubInterstitial` instance variable, and instantiate it with an ad unit ID. You can then register your activity as the interstitial's `InterstitialAdListener`:

```java
// Remember that "this" refers to your current activity.
interstitial.setInterstitialAdListener(this);
```

You are now ready to display an ad, which is done in three steps:
 
1. Call `load()` to begin prefetching the ad. 
2. Call `isReady()` to check that the interstitial has been successfully prefetched. 
3. If `isReady()` returns true, display the interstitial by calling the `show()` method.

Finally, make sure to call `destroy()` in your Activity's `onDestroy()` method.

```java
public class ExampleActivity extends Activity implements InterstitialAdListener {
    MoPubInterstitial mInterstitial;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
        mInterstitial = new MoPubInterstitial(this, YOUR_INTERSTITIAL_AD_UNIT_ID_HERE);
        mInterstitial.setInterstitialAdListener(this);
        mInterstitial.load();
    }

    @Override
    protected void onDestroy() {
        mInterstitial.destroy();
        super.onDestroy();
    }

    // InterstitialAdListener methods
    @Override
    public void onInterstitialLoaded(MoPubInterstitial interstitial) {
        if (interstitial.isReady()) {
            mInterstitial.show();
        } else {
            // Other code
        }
    }

    @Override
    public void onInterstitialFailed(MoPubInterstitial interstitial, MoPubErrorCode errorCode) {}

    @Override
    public void onInterstitialShown(MoPubInterstitial interstitial) {}

    @Override
    public void onInterstitialDismissed(MoPubInterstitial interstitial) {}
}
```

See InterstitialsTab.java from the SimpleAdsDemo for a full example.

#### 4. Callbacks
Implementing the `InterstitialAdListener` interface allows you to be notified of the following events:

```java
// Sent when the interstitial has successfully retrieved an ad.
public void onInterstitialLoaded(MoPubInterstitial interstitial);

// Sent when the interstitial has failed to retrieve an ad. You can use the MoPubErrorCode value to diagnose the cause of failure.
public void onInterstitialFailed(MoPubInterstitial interstitial, MoPubErrorCode errorCode);

// Sent when the interstitial has been presented on the screen, atop your application's content.
public void onInterstitialShown(MoPubInterstitial interstitial);

// Sent when the interstitial has been dismissed from the screen and is no longer atop your application's content.
public void onInterstitialDismissed(MoPubInterstitial interstitial);
```