This category affects:
* Permanently enables [private browsing mode](https://support.mozilla.org/en-US/kb/Private%20Browsing)
* Data which are collected during the browsing session (Session Management) + Prevents Firefox from storing data filled in web page forms
* Private Browsing related settings which are cleared after the Browser is shutdown
* Disables the internal Firefox password manager 


The following changes are made to this section:

```javascript
user_pref("browser.sessionstore.postdata", 0);
user_pref("browser.sessionstore.enabled", false);
user_pref("browser.cache.offline.enable", false);
user_pref("browser.privatebrowsing.autostart", true);
user_pref("extensions.ghostery.privateBrowsing", true);
user_pref("privacy.sanitize.sanitizeOnShutdown", true);
user_pref("privacy.clearOnShutdown.cache", true);
user_pref("privacy.clearOnShutdown.cookies", true);
user_pref("privacy.clearOnShutdown.downloads", true);
user_pref("privacy.clearOnShutdown.formdata", true);
user_pref("privacy.clearOnShutdown.history", true);
user_pref("privacy.clearOnShutdown.offlineApps", true);
user_pref("privacy.clearOnShutdown.passwords", true);
user_pref("privacy.clearOnShutdown.sessions", true);
//user_pref("privacy.clearOnShutdown.siteSettings", false);
user_pref("places.history.enabled", false);
user_pref("network.cookie.lifetimePolicy", 2);
user_pref("browser.cache.disk.enable", false);
//user_pref("browser.cache.memory.enable", false);
user_pref("browser.cache.disk_cache_ssl", false);
user_pref("signon.rememberSignons", false);
user_pref("browser.history_expire_days", 0);
user_pref("browser.history_expire_sites", 0);
user_pref("browser.history_expire_visits", 0);
user_pref("browser.download.manager.retention", 0);
user_pref("browser.formfill.enable", false);
user_pref("browser.formfill.expire_days", 0);
user_pref("browser.sessionstore.privacy_level", 2);
user_pref("browser.helperApps.deleteTempFileOnExit", true);
user_pref("browser.pagethumbnails.capturing_disabled", true);
```



| Pref| Explanation | Link | Firefox Version | Deprecated since 
| :--- | :----: | :----: | :----: | ----: | 
| [browser.sessionstore.postdata](http://kb.mozillazine.org/Browser.sessionstore.postdata) | Cell   | Cell  | | |
| [browser.sessionstore.enabled](http://kb.mozillazine.org/Browser.sessionstore.enabled) | Center | Right | |  |
| [browser.cache.offline.enable](http://kb.mozillazine.org/Browser.cache.offline.enable) | Center | Right | | |
| [browser.privatebrowsing.autostart](https://support.mozilla.org/en-US/kb/Private-Browsing) | Center | Right | | |
| [extensions.ghostery.privateBrowsing](https://wiki.mozilla.org/PrivateBrowsing) | optional if Ghostery installed| Right | | |
| [privacy.sanitize.sanitizeOnShutdown](https://support.mozilla.org/en-US/kb/Clear%20Recent%20History#w_how-do-i-make-firefox-clear-my-history-automatically) | Center | Right | | |
| privacy.clearOnShutdown.cache | Center | Right | | |
| privacy.clearOnShutdown.cookies | Center | Right | | |
| privacy.clearOnShutdown.downloads | Center | Right | | |
| privacy.clearOnShutdown.formdata| Center | Right | | |
| privacy.clearOnShutdown.history | Center | Right | | |
| privacy.clearOnShutdown.offlineApps | Center | Right | | |
| privacy.clearOnShutdown.passwords | Center | Right | | |
| privacy.clearOnShutdown.sessions | Center | Right | | |
| privacy.clearOnShutdown.siteSettings | Center | Right | | |
| places.history.enabled | Center | Right | | |
| [network.cookie.lifetimePolicy](http://kb.mozillazine.org/Network.cookie.lifetimePolicy#2) | Center | Right | | |
| [browser.cache.disk.enable](http://kb.mozillazine.org/Browser.cache.disk.enable) | Center | Right | | |
| [browser.cache.memory.enable](http://kb.mozillazine.org/Browser.cache.memory.enable) | Center | Right | | |
| [browser.cache.disk_cache_ssl](http://kb.mozillazine.org/Browser.cache.disk_cache_ssl) | Center | Right | | |
| [signon.rememberSignons](http://kb.mozillazine.org/Signon.autofillForms) | Center | Right | | |
| [browser.history_expire_days](http://kb.mozillazine.org/Browser.history_expire_days) | Center | Right | | |
| [browser.history_expire_sites](http://kb.mozillazine.org/Browser.history_expire_sites) | Center | Right | | |
| browser.sessionstore.enabled | Center | Right | | |
| [browser.history_expire_visit](http://kb.mozillazine.org/Browser.history_expire_visits) | Center | Right | | |
| browser.download.manager.retention | Center | Right | | |
| browser.formfill.enable | Center | Right | | |
| browser.formfill.expire_day | Center | Right | | |
| [browser.sessionstore.privacy_level](http://kb.mozillazine.org/Browser.sessionstore.privacy_level#2) | Center | Right | | |
| [browser.helperApps.deleteTempFileOnExit](https://bugzil.la/238789#c19) | Center | Right | | |
| [browser.pagethumbnails.capturing_disabled](https://support.mozilla.org/en-US/questions/973320) | Center | Right | | |