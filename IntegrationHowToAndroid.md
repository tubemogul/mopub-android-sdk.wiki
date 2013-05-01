# Android Integration

This document details the process of integrating the MoPub SDK with your Android application. If you have any questions, don't hesitate to email us at [support@mopub.com](mailto:support@mopub.com).

Here are the basic integration steps:

1. Check out the files from our repository.
1. Add our SDK to your Eclipse project.
1. Create ad units in your app.

## Download the Files

The recommended way to download the MoPub SDK is to check out a copy of the repository through git:

    git clone git://github.com/mopub/mopub-client.git

## Eclipse Integration

The MoPub Android SDK is a library project located in the Android/mopub-android-sdk folder. It requires Android version 1.6 (Donut) or greater.

1. Make sure the Android SDK files are in the same parent folder as your project.
1. Import the mopub-android-sdk library project into your workspace by clicking __File > Import...__ and choosing __Existing Projects into Workspace__.
1. Click __Browse...__ and select the Android/mopub-android-sdk folder. Then, click __Finish__.
1. In the Eclipse __Package Explorer__, right-click your project folder and select __Properties__.
1. Choose __Android__ from the sidebar.
1. Click __Add...__ under the __Library__ section, and select the mopub-android-sdk project.

If you plan to use AdMob or Millennial Media, you will need to integrate their SDKs natively. Detailed instructions for doing that can be found here:
[Android Native SDK Integration](https://github.com/mopub/mopub-client/wiki/IntegrationHowToThirdPartyAndroid)

## Displaying Ads

Once you've completed the above steps, you can start displaying ads in your application by following the simple instructions on the [Banner Ads](Banner-Integration-For-Android) or [Interstitial Ads](Interstitial-Integration-For-Android) pages.