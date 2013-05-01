## Passing Latitude and Longitude

Android will automatically pass over latitude and longitude coordinates, if available.

## Passing Keywords

Pass the keywords from your app to MoPub as a comma-separated list in the ad view.
They should be in the format of key value pairs (e.g. m_age:24). You can use any characters except for "&" and "="

```java
MoPubView mpv = (MoPubView) findViewById(R.id.adview);
mpv.setAdUnitId("AD_UNIT_ID");
mpv.setKeywords("m_age:24,m_gender:m,m_marital:single");
mpv.loadAd();
```

* Using the same key value pairs, target campaigns using the keyword targeting function in the "Advanced Targeting" dropdown.
  * To target multiple keywords, use AND. If you want to use the OR clause, separate the keywords by a new line.
  * e.g. m_gender:m AND m_age:25
