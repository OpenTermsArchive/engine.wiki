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
# Multi-pages documents

Some documents are divided between multiple web pages.

* Facebook documents : 
  * https://www.facebook.com/communitystandards
