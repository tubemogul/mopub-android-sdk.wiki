// todo remove mention of iOS

Starting in version 1.9 of the MoPub SDK, MoPub-enabled applications are now able to receive targeted ads from Facebook as part of a test program. To enable Facebook targeted ads in your app, an identifier will be appended as a keyword to ad requests originating from the MoPub SDK. This identifier allows Facebook to select ads that will be displayed in your app and serve them via MoPub Marketplace, MoPub's real-time bidding ad exchange.

A new keyword provider class in the MoPub SDK is used to enable this behavior; for more information, see MPFacebookKeywordProvider.h/.m (iOS) or FacebookKeywordProvider.java (Android). You may safely remove these files from the MoPub SDK if you do not wish to receive relevant ads from Facebook.