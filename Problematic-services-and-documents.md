# Javascript errors

Some documents, when fetched, strongly differ from their Web counterpart, because of Javascript not being handled by our fetcher. 

* Facebook documents : 
  * https://www.facebook.com/policies/commerce 
  ```
  "commercePolicy": {
    "location": "https://www.facebook.com/policies/commerce",
    "contentSelector": "#PolicyPageAppContent",
    "filters": [
      "removeHelpButtons",
      "cleanUrls"
    ]
  }
  ```
  * https://www.facebook.com/policies/ads/
  ```
  "advertisingPolicy": {
    "location": "https://www.facebook.com/policies/ads/",
    "contentSelector": "#PolicyPageAppContent",
    "filters": [
      "removeHelpButtons",
      "cleanUrls"
    ]
  }
  ```
  * https://www.facebook.com/policies/pages_groups_events/
  ```
  "pagesPolicy": {
    "location": "https://www.facebook.com/policies/pages_groups_events/",
    "contentSelector": "#PolicyPageAppContent",
    "filters": [
      "removeHelpButtons",
      "cleanUrls"
    ]
  }
  ```
* [WeChatOpenPlatform operating rules](https://mp.weixin.qq.com/cgi-bin/announce?action=getannouncement&announce_id=1512986091&version=1&lang=enEN&platform=2)
```
"operatingRules": {
  "location": "https://mp.weixin.qq.com/cgi-bin/announce?action=getannouncement&announce_id=1512986091&version=1&lang=enEN&platform=2",
  "contentSelector": ".mp-body"
}
```
# Multi-pages documents

Some documents are divided between multiple web pages.

* Facebook documents : 
  * https://www.facebook.com/communitystandards
* Google documents :
  * GoogleAds : AdImplementationPolicies : https://support.google.com/adsense/answer/1346295?hl=en&ref_topic=1271508
  * GoogleAdSense : AdMob Publisher Guidelines and Policies. : https://support.google.com/admob/answer/6128543?ref_topic=2745287&hl=en

# Documents without proper document-type

* Google documents : 
  * GoogleAdSense : in the [TOS](https://www.google.com/adsense/tc/2018/UnitedKingdom.html), two optional subservices docs are referenced : https://support.google.com/programmable-search/answer/1714300 and https://support.google.com/admob/answer/6128543?ref_topic=2745287&hl=en (already present under this [section](#multi-pages-documents). As we lack a proper document type yet we put them aside. 