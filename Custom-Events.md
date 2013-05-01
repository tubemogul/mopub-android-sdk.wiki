## Custom Event Classes for Android

Custom events allow you to support native ad networks not bundled with the MoPub SDK, or to execute any of your application code from the MoPub web interface.

## Quick Start for Banners

1.    Create a subclass of `CustomEventBanner` in your application.

2.    Override the `loadAd(Context, CustomEventBannerListener, Map<String, Object>, Map<String, String>)` method and implement code that requests an ad.

3.    When your ad loads successfully, you must notify MoPub of the event and display your ad by calling the `onBannerLoaded(View)` method on the `CustomEventBannerListener` object (passed in `loadAd`).

4.    Similarly, you must notify the `CustomEventBannerListener` object when your ad fails to load by calling the `onBannerFailed(MoPubErrorCode)` method on the listener object. You should pass a suitable MoPubErrorCode constant (see MoPubErrorCode.java).

5.    (Optional) Notify the listener object of other ad lifecycle events via the corresponding methods on `CustomEventBannerListener`.

    `public void onBannerClicked();`  
    `public void onLeaveApplication();`

6.    (Optional) Override the `onInvalidate()` method of `CustomEventBanner` if your custom event requires any sort of cleanup.

7.    Finally, on the MoPub web interface, create a network with the "Custom Native Network" type. Place the fully-qualified class name of your custom event (e.g. `com.company.project.YourCustomEventBanner`) in the "Custom Class" column.

    Once you've completed these steps, the MoPub SDK will be able to automatically instantiate your `CustomEventBanner` subclass when your application is running. You do not need to instantiate any of these subclasses in your application code. **Note:** the MoPub SDK will instantiate a new `CustomEventBanner` object on every ad call, so you can safely make changes to the custom event object's internal state without affecting subsequent ad calls.

Note: You may get a ClassNotFoundException if your application extends Activity or has a specified name in the manifest.  You can avoid the error if you move the custom event file into the MoPub SDK folder (i.e. com.mopub.mobileads.YourAdapterName).

## Quick Start for Interstitials

1.    Create a subclass of `CustomEventInterstitial` in your application.

2.    Override the `loadInterstitial(Context, CustomEventInterstitialListener, Map<String, Object>, Map<String, String>)` method and implement code that requests an interstitial.

3.    Override the `showInterstitial()` method and implement code that displays your interstitial.

4.    When your ad loads successfully, you must notify MoPub of the event and display your ad by calling the `onInterstitialLoaded()` method on the `CustomEventInterstitialListener` object (passed in `loadAd`).

5.    Similarly, you must notify the `CustomEventInterstitialListener` object when your ad fails to load by calling the `onInterstitialFailed(MoPubErrorCode)` method on the listener object.

6.    (Optional) Notify the listener object of other ad lifecycle events via the corresponding methods on `CustomEventInterstitialListener`.

    `public void onInterstitialShown();`  
    `public void onInterstitialDismissed();`  
    `public void onInterstitialClicked();`  
    `public void onLeaveApplication();`

7.    (Optional) Override the `onInvalidate()` method of `CustomEventInterstitial` if your custom event requires any sort of cleanup.

8.    Finally, on the MoPub web interface, create a network with the "Custom Native Network" type. Place the fully-qualified class name of your custom event (e.g. `com.company.project.YourCustomEventInterstitial`) in the "Custom Class" column.

Once you've completed these steps, the MoPub SDK will be able to automatically instantiate your CustomEventInterstitial subclass when your application is running. You do not need to instantiate any of these subclasses in your application code. **Note:** the MoPub SDK will instantiate a new `CustomEventInterstitial` object on every ad call, so you can safely make changes to the custom event object's internal state without affecting subsequent ad calls.

## Passing Extra Data To Custom Events

The `loadAd()` / `loadInterstitial()` method of your custom event subclass exposes two Map objects that you may use to provide your custom event with any additional data it needs: `Map<String, Object> localExtras` and `Map<String, String> serverExtras`.

The localExtras Map can be set anywhere in your application code by calling `MoPubView.setLocalExtras(Map<String, Object>)` or `MoPubInterstitial.setLocalExtras(Map<String, Object>)`.

The serverExtras Map is populated with data entered in the MoPub web interface. Specifically, after navigating to the Custom Native Network edit page, you can select the "Custom Class" column and enter a JSON object with String keys and values in the Data field (e.g. `{"id": "12345", "foo": "bar"}`). This is particularly useful for passing down third-party Network IDs without making changes to your application code.

## Sample Custom Event Classes

For your convenience, we have included several examples of Custom Event classes written for popular third-party networks. You may copy the following files from the `Android/extras/src/com/mopub/mobileads/customeventclasses/` directory and place them in your project with minimal modification:

`ChartboostInterstitial.java`  
`GreystripeBanner.java`  
`GreystripeInterstitial.java`  
`InMobiBanner.java`  
`InMobiInterstitial.java`  

***

#### Custom Event Methods (Deprecated)

Custom Event Methods have been deprecated as of MoPub SDK v1.10.

**Note:** If both a Custom Event Class and a Method are entered, priority is given to the Custom Event Class on SDK v1.10 and later. Custom Event Methods will continue to function normally in versions of your application that have an older SDK installed. 