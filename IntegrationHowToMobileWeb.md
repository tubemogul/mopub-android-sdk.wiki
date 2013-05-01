# Mobile Web Integration

MoPub supports a simple Javascript tag to integrate our ad serving technology into your mobile websites. Simply include the following tags, customized with your ad unit ID and creative size.

## Details

Paste the following code snippet into your mobile webpage where you'd like to see ads appear:

```html
        <script type="text/javascript"><!--
        mopub_ad_unit = "<<YOUR AD UNIT ID HERE>>";
        mopub_ad_width = 320; // optional
        mopub_ad_height = 50; // optional
        mopub_keywords = "custom keywords"; // optional
        //-->
        </script> 
        <script src="http://ads.mopub.com/js/client/mopub.js"></script> 
```

Be sure to replace `<<YOUR AD UNIT ID HERE>>` with the correct Ad Unit ID, for example `agltb3B1Yi1pbmNyDAsSBFNpdGUY2fgDDA`.