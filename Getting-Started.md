# Getting Started

This document details the process of integrating the MoPub SDK with your Android application. If you have any questions, don't hesitate to email us at [support@mopub.com](mailto:support@mopub.com).

Here are the basic integration steps:

1. Check out the files from our repository.
2. Add our SDK to your Eclipse project.
3. Create ad units in your app.

## Download the Files

The recommended way to download the MoPub SDK is to check out a copy of the repository through git:

    git clone git://github.com/mopub/mopub-android-sdk.git

## Eclipse Integration

The MoPub Android SDK is a library project located in the mopub-sdk folder. It requires Android version 1.6 (Donut) or greater.

1.    Import the mopub-sdk library project into your workspace by clicking __File > Import...__ and choosing __Existing Projects into Workspace__.

    ![image](images/import_sdk_1.png)
    ![image](images/import_sdk_2.png)

2.    Click __Browse...__ and select the mopub-sdk folder. Then, click __Open__.

    ![image](images/import_sdk_3.png)
    ![image](images/import_sdk_4.png)

3.    To add it to your project, go to the Eclipse __Package Explorer__, right-click your project folder and select __Properties__.
4.    Choose __Android__ from the sidebar.

    ![image](images/add_sdk_to_app_1.png)

5.    Click __Add...__ under the __Library__ section, and select the mopub-sdk project.

    ![image](images/add_sdk_to_app_2.png)

If you plan to use a third-party ad network (such as AdMob or Millennial Media), you will need to integrate their SDKs natively. Detailed instructions for doing that can be found here: [[Integrating Third Party Ad Networks]].

## Displaying Ads

Once you've completed the above steps, you can start displaying ads in your application by following the simple instructions on the [[Banner Ad|Banner Integration]] or [[Interstitial Ad|Interstitial Integration]] pages.