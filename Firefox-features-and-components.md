This category affects:
* Firefox related stuff like telemetry and experiments
* Integrated features like PDF reader, Browser Tabs/Newpage, ...


The following changes are made to this section:

```javascript
user_pref("toolkit.telemetry.enabled", false);
user_pref("toolkit.telemetry.unified", false);
user_pref("experiments.supported", false);
user_pref("experiments.enabled", false);
user_pref("privacy.trackingprotection.enabled", true);
user_pref("privacy.trackingprotection.pbmode.enabled", true);
user_pref("pdfjs.disabled", true);
user_pref("datareporting.healthreport.uploadEnabled", false);
user_pref("datareporting.healthreport.service.enabled", false);
user_pref("datareporting.policy.dataSubmissionEnabled", false);
user_pref("browser.newtabpage.enhanced", false);
user_pref("browser.newtab.preload", false);
user_pref("browser.newtabpage.directory.ping", "");
user_pref("browser.newtabpage.directory.source", "data:text/plain,{}");
user_pref("browser.selfsupport.url", "");
user_pref("loop.logDomains", false);
//user_pref("loop.enabled", false);
//user_pref("app.update.auto", true);
user_pref("browser.safebrowsing.enabled", true);
user_pref("browser.safebrowsing.malware.enabled", true);
user_pref("browser.safebrowsing.downloads.remote.enabled", false);
user_pref("browser.pocket.enabled", false);
```



| Pref| Explanation | Link | Since Firefox Version | Deprecated since
| :--- | :----: | :----: | :----: | ----: |
| [toolkit.telemetry.enabled](https://wiki.mozilla.org/Platform/Features/Telemetry) | Cell | Cell  | | | 
| [toolkit.telemetry.unified](https://gecko.readthedocs.org/en/latest/toolkit/components/telemetry/telemetry/preferences.html) | Center | Right | | | 
| [experiments.supported](https://wiki.mozilla.org/Telemetry/Experiments) | Cell | Cell  | | | 
| experiments.enabled | Center | Right | | | 
| [privacy.trackingprotection.enabled](https://wiki.mozilla.org/Security/Tracking_protection) | Cell   | Cell  | | | 
| [privacy.trackingprotection.pbmode.enabled](https://support.mozilla.org/en-US/kb/tracking-protection-pbm) | Center | Right | | | 
| [pdfjs.disabled](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2015-2743) | Cell   | Cell  | | | 
| [datareporting.healthreport.uploadEnabled](https://support.mozilla.org/en-US/kb/firefox-health-report-understand-your-browser-perf) | Center | Right | | | 
| datareporting.healthreport.service.enabled | Cell   | Cell  | | | 
| [datareporting.policy.dataSubmissionEnabled](https://gecko.readthedocs.org/en/latest/toolkit/components/telemetry/telemetry/preferences.html) | Center | Right | | | 
| [browser.newtabpage.enhanced](http://www.thewindowsclub.com/disable-remove-ad-tiles-from-firefox) | Cell | Cell  | | | 
| browser.newtab.preload | Center | Right | | | 
| [browser.newtabpage.directory.ping](https://wiki.mozilla.org/Tiles/Technical_Documentation#Ping) | Cell | Cell  | | | 
| [browser.newtabpage.directory.source](https://gecko.readthedocs.org/en/latest/browser/browser/DirectoryLinksProvider.html#browser-newtabpage-directory-source) | Center | Right | | | 
| [browser.selfsupport.url](https://wiki.mozilla.org/Advocacy/heartbeat) | Cell   | Cell  | | | 
| [loop.logDomains](https://www.mozilla.org/en-US/firefox/45.0/releasenotes/) | Cell   | Cell  | 45 | |
| [loop.enabled](https://wiki.mozilla.org/Loop) | Center | Right | | | 
| app.update.auto | Cell | Cell  | | | 
| [browser.safebrowsing.enabled](http://kb.mozillazine.org/Browser.safebrowsing.enabled) | Center | Right | | | 
| [browser.safebrowsing.malware.enabled](http://kb.mozillazine.org/Browser.safebrowsing.malware.enabled) | Center | Right | | | 
| [browser.safebrowsing.downloads.remote.enabled](https://wiki.mozilla.org/Security/Application_Reputation) | Center | Right | 39 | | 
| [browser.pocket.enabled](https://support.mozilla.org/en-US/kb/save-web-pages-later-pocket-firefox) | Center | Right | | | 