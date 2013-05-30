# Getting Started

This document details the process of integrating the MoPub SDK with your Android application. If you have any questions, don't hesitate to email us at [support@mopub.com](mailto:support@mopub.com).

Here are the basic integration steps:

1. Check out the files from our repository.
2. Add our SDK to your Eclipse project.
3. Create ad units in your app.

## Download the MoPub Android SDK

The MoPub SDK is distributed as source code that you must include in your application.  MoPub provides two prepackaged archives of source code:

- **[MoPub Android Full SDK.zip](https://s3.amazonaws.com/mopub-android-sdk/mopub-android-full-sdk.zip)**
  
  Includes everything you need to serve HTML and MRAID MoPub advertisiments *and* built-in support for two major third-party ad networks - [Google AdMob](http://www.google.com/ads/admob/) and [Millennial Media](http://www.millennialmedia.com/) - including the required third party binaries.

- **[MoPub Android Base SDK.zip](https://s3.amazonaws.com/mopub-android-sdk/mopub-android-base-sdk.zip)**

  Includes everything you need to serve HTML and MRAID MoPub advertisements.  No third party ad networks are included.

## Eclipse Integration

The MoPub Android SDK archive contains a library project called `mopub-sdk`. It requires Android version 1.6 (Donut) or greater.

1.    Import the mopub-sdk archive into your workspace by clicking __File > Import...__ and choosing __Existing Projects into Workspace__.

    ![image](images/import_sdk_1.png)

2.    Click the __Select Archive File__ button then click __Browse...__

    ![image](images/import_sdk_2.png)

3.    Select the mopub-sdk archive file. Then, click __Open__.

    ![image](images/import_sdk_3.png)

4.    ...then __Finish__.  

    ![image](images/import_sdk_4.png)

## Adding the SDK to Your Project

1.    Go to the Eclipse __Package Explorer__, right-click your project folder and select __Properties__.

2.    Choose __Android__ from the sidebar.

    ![image](images/add_sdk_to_app_1.png)

3.    Click __Add...__ under the __Library__ section, and select the mopub-sdk project.

    ![image](images/add_sdk_to_app_2.png)
    
## Adding Ad Network Libraries to Your Project
  If you are using the full bundle you will need to add the Jar files for the supported ad networks to the build path of your project.
    
1.    Go to the Eclipse __Package Explorer__, right-click your project folder and select __Properties__.

2.    Choose __Java Build Path__ from the sidebar.

    ![image](images/build_path_annotated.png)

3.    Click __Add Jars__, open the __mopub-sdk/libs__ section of the tree and add all of the files it contains.

    ![image](images/jar_selection_annotated.png)

## Updating your Android Manifest

Your AndroidManifest.xml will need to be updated in order to complete the SDK integration. Add the following permissions and activity declarations according to the bundle you are integrating.

### Full Bundle:

  Declare the following permissions:

  ```xml
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
  ```

  Declare the following activities:

  ```xml
  <activity android:name="com.mopub.mobileads.MoPubActivity" android:configChanges="keyboardHidden|orientation"/>
  <activity android:name="com.mopub.mobileads.MraidActivity" android:configChanges="keyboardHidden|orientation"/>
  <activity android:name="com.mopub.mobileads.MraidBrowser" android:configChanges="keyboardHidden|orientation"/>
  <activity android:name="com.google.ads.AdActivity" android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize" />
  <activity android:name="com.millennialmedia.android.MMActivity" android:theme="@android:style/Theme.Translucent.NoTitleBar" android:configChanges="keyboardHidden|orientation|keyboard" />
  <activity android:name="com.millennialmedia.android.VideoPlayer" android:configChanges="keyboardHidden|orientation|keyboard" />
  ```

### Base Bundle:

  Declare the following permissions:

  ```xml
  <uses-permission android:name="android.permission.INTERNET" />
  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
  ```

  **Note:** `ACCESS_COARSE_LOCATION` or `ACCESS_FINE_LOCATION` are only needed if you want the device to automatically send the user's location for targeting.

  Declare the following activities:

  ```xml
  <activity android:name="com.mopub.mobileads.MoPubActivity" android:configChanges="keyboardHidden|orientation"/>
  <activity android:name="com.mopub.mobileads.MraidActivity" android:configChanges="keyboardHidden|orientation"/>
  <activity android:name="com.mopub.mobileads.MraidBrowser" android:configChanges="keyboardHidden|orientation"/>
  ```

## Using the GitHub Repository Source Code

While the bundled zips are the preferred method to install the MoPub SDK you can, instead, clone the git repository:

	git clone git://github.com/mopub/mopub-android-sdk.git

The installation instructions are similar to the ones outlined above for the zip archives. To install the base SDK you must import the `mopub-sdk` folder as an existing project into the workspace. This is equivalent to using the `mopub-android-base-sdk.zip` bundle described above. If you plan to use a third-party ad network, you will need to integrate its SDK natively. Detailed instructions for doing so can be found here: [[Integrating Third Party Ad Networks]].

## Displaying Ads

Once you've completed the above steps, you can start displaying ads in your application by following the simple instructions on the [[Banner Ad|Banner Integration]] or [[Interstitial Ad|Interstitial Integration]] pages.