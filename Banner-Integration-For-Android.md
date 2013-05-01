# Banner Integration for Android

Simple ways to integrate the MoPub SDK into your Android projects.  Check out the [[simpleadsdemo|https://github.com/mopub/mopub-client/tree/master/Android/mopub-android-simpleadsdemo]] example for a complete sample.  

## Basic integration

#### 1. Add the source files to your project

See the instructions on how to integrate the mopub-android-sdk library project: [[Getting Started Guide|GettingStarted]].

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

#### 3. Define your ad banner slots in the layout XML

Add the following XML block to your layout definition (eg. main.xml):

```xml
<com.mopub.mobileads.MoPubView
    android:id="@+id/adview"
    android:layout_width="fill_parent"
    android:layout_height="50dp"
/>
```

#### 4. Load ads into your banner slots

Add the following code snippet into your Activity:

```java
// Declare an instance variable for your MoPubView.
private MoPubView mAdView;
```

Add the following code snippet in your Activity's `onCreate()` method:

```java
mAdView = (MoPubView) findViewById(R.id.adview);
mAdView.setAdUnitId("xxxxxxxxxxx"); // Enter your Ad Unit ID from www.mopub.com
mAdView.loadAd();
```

Add the following code snippet in your Activity's `onDestroy()` method:

```java
mAdView.destroy();
```

## Listener interface

`MoPubView` includes a listener interface called `BannerAdListener` which you can implement in order to stay informed about ad lifecycle events. `BannerAdListener` includes the following methods:

```java
// Sent when the banner has successfully retrieved an ad.
public void onBannerLoaded(MoPubView banner);

// Sent when the banner has failed to retrieve an ad. You can use the MoPubErrorCode value to diagnose the cause of failure.
public void onBannerFailed(MoPubView banner, MoPubErrorCode errorCode);

// Sent when the user has tapped on the banner.
public void onBannerClicked(MoPubView banner);

// Sent when the banner has just taken over the screen.
public void onBannerExpanded(MoPubView banner);

// Sent when an expanded banner has collapsed back to its original size.
public void onBannerCollapsed(MoPubView banner);
```

As an example, to listen for an "ad loaded" event, you could have your Activity implement the interface:

```java
public class ExampleActivity extends Activity implements BannerAdListener {
    @Override
    public void onBannerLoaded(MoPubView banner) {
        Toast.makeText(getApplicationContext(), 
            "Banner successfully loaded.", Toast.LENGTH_SHORT).show();
    }

    // ... other BannerAdListener methods ...
}
```

and then pass your Activity to the MoPubView:

```java
mAdView.setBannerAdListener(this);
```

## Refreshing Ads

The AdView will automatically refresh an ad unit at a time interval specified via the MoPub web interface. You can also programmatically toggle auto-refresh on a particular AdView using the setAutorefreshEnabled method.

## Note

Eclipse sometimes likes to add an "import android.R" statement at the top of your files that use resources, especially when you ask Eclipse to sort or otherwise manage imports. This will cause yourmake to break. Look out for these erroneous import statements and delete them.