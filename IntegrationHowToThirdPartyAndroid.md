The MoPub SDK can mediate any ad network through our server-to-server partners, adapters, and custom events capabilities. A full list of supported networks can be found [here](http://www.mopub.com/products/ad-network-mediation/).

We offer 'plug-and-play' solutions for [AdMob](http://admob.com), [iAd](http://advertising.apple.com), [Chartboost](https://chartboost.com), and [Millennial Media](http://millennialmedia.com). To set these integrations up, follow these instructions.

# Integration Guide for Android

## Third-Party Ads

Our drop-in code allows you to serve a variety of ads without ever managing outside SDKs. However, if you still feel the need to integrate native ad networks such as Google AdMob or Millennial Media, we've provided an easy solution.

### Steps
#### 1. Add the network adapter files to your project

The `extras/com/mopub/mobileads/networkadapters` folder contains a set of network adapters; simply copy the ones you want into `com.mopub.mobileads` in your `src/` directory. Currently, our SDK supports the following third-party ad types:

* Google AdMob
* (i) Google AdMob banner ads (`GoogleAdMobAdapter.java`)
* (ii) Google AdMob interstitial ads (`GoogleAdMobInterstitialAdapter.java`)
* Millennial Media (**minimum SDK version requirement: 4.5**)
* (i) banner ads (`MillennialAdapter.java`)
* (ii) interstitial ads (`MillennialInterstitialAdapter.java`)
* Chartboost
* (ii) interstitial ads (`ChartboostInterstitial.java`)

#### 2. Link the native SDKs
Incorporate the native SDKs into your project. This typically involves copying a .jar file to your `libs/` directory and adding an entry to your build path. Specific instructions can be found by visiting the ad networks' developer pages.

#### 3. Make SDK-specific additions to your AndroidManifest.xml file
Native SDKs typically require you to add activity descriptions and permissions to your manifest file. You can find out what information to add by visiting the ad networks' developer pages. As an example, the following snippet contains the manifest additions needed to integrate Millennial Media ads (as of SDK version 4.2.3).

```xml
    <application ...
        <activity android:name="com.millennialmedia.android.MMAdViewOverlayActivity"
         android:theme="@android:style/Theme.Translucent.NoTitleBar" />
        <activity android:name="com.millennialmedia.android.VideoPlayer"
         android:theme="@android:style/Theme.NoTitleBar.Fullscreen"
         android:configChanges="keyboardHidden|orientation|keyboard" />
    ...
    </application>
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

#### 4. Display banner ads and interstitials as usual
No changes are required to any of the other code! Be sure to visit the MoPub dashboard to set up the corresponding network campaigns and target the proper ad units. For additional network tips and other Frequently Asked Questions, take a look at: http://help.mopub.com