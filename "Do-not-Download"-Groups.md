Normally when a HTML web page is downloaded, any images, fonts, JavaScript, CSS, or other **embedded** URLs are also downloaded at the same time. Sometimes, however, you don't want these embedded URLs to be automatically downloaded:

* You may not want to download embedded [advertisement images](https://github.com/davidfstr/Crystal-Web-Archiver/issues/72#issuecomment-1902477658).
* A particular domain containing embedded URLs might alway respond with an [error page](https://github.com/davidfstr/Crystal-Web-Archiver/issues/72#issuecomment-1688967913).
* A particular domain containing embedded URLs [might not respond at all](https://github.com/davidfstr/Crystal-Web-Archiver/issues/72#issue-1317509567).
* Some URLs may be incorrectly identified as embedded. In particular some [Script References to URLs with an image file extension](https://github.com/davidfstr/Crystal-Web-Archiver/issues/107) might not actually be embdded.

To avoid automatically downloading embedded URLs that match a particular URL pattern, create a new Group with the desired URL pattern and check the "Do not download" advanced option:
<img width="670" alt="Screen Shot 2024-01-20 at 9 56 29 PM" src="https://github.com/davidfstr/Crystal-Web-Archiver/assets/764688/0eca2088-ac0d-48d7-bef7-9d7ac02d9532">
<img width="958" alt="Screen Shot 2024-01-20 at 9 56 55 PM" src="https://github.com/davidfstr/Crystal-Web-Archiver/assets/764688/6d08f679-0851-4d18-88d2-d71215dd522d">

Note that a URL will be marked as 🚫 only if it is in at least 1 "do not group" group AND it is not in any groups which are not marked as "do not download".