This category affects:
* Firefox wants to (at startup) connect to some services, this is _fixed_ in this category. It also _corrects_ DNS related problems, prefetch search suggestion made connections which possible harms your browser security due known leaks.

The following changes are made to this section:

```javascript
user_pref("network.prefetch-next", false);
user_pref("browser.search.geoip.url", "");
user_pref("network.dns.disablePrefetch", true);
user_pref("network.dns.disablePrefetchFromHTTPS", true);
user_pref("network.predictor.enabled", false);
user_pref("network.seer.enabled", false);
user_pref("browser.search.suggest.enabled", false);
user_pref("browser.urlbar.suggest.searches", false);
user_pref("browser.casting.enabled", false);
user_pref("media.gmp-gmpopenh264.enabled", false);
user_pref("media.gmp-manager.url", "");
user_pref("network.http.speculative-parallel-limit", 0);
user_pref("browser.aboutHomeSnippets.updateUrl", "");
user_pref("browser.search.update", false);
```



| Pref| Explanation   | Link | Firefox Version | Deprecated since
| :--- | :----: | :----: | :----: | ----: |
| [network.prefetch-next](http://kb.mozillazine.org/Network.prefetch-next) | Cell   | Cell  | | |
| [browser.search.geoip.url](https://support.mozilla.org/en-US/kb/how-stop-firefox-making-automatic-connections#w_geolocation-for-default-search-engine) | Center | Right | |  |
| [network.dns.disablePrefetch](http://kb.mozillazine.org/Network.dns.disablePrefetch) | Cell   | Cell  | | |
| [network.dns.disablePrefetchFromHTTPS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Controlling_DNS_prefetching) | Center | Right | |  |
| [network.predictor.enabled](https://wiki.mozilla.org/Privacy/Reviews/Necko) | Cell   | Cell  | | |
| [network.seer.enabled](https://wiki.mozilla.org/Privacy/Reviews/Necko#Principle:_Real_Choice) | Center | Right | | | 
| [browser.search.suggest.enabled](http://kb.mozillazine.org/Browser.search.suggest.enabled) | Cell   | Cell  | | |
| browser.urlbar.suggest.searches | Center | Right | |  |
| [browser.casting.enabled](https://bugzil.la/1111967) | Cell   | Cell  | | |
| [media.gmp-gmpopenh264.enabled](https://support.mozilla.org/en-US/kb/how-stop-firefox-making-automatic-connections#w_media-capabilities) | Center | Right | |  |
| [media.gmp-manager.url](http://andreasgal.com/2014/10/14/openh264-now-in-firefox/) | Cell   | Cell  | | |
| [network.http.speculative-parallel-limit](https://support.mozilla.org/en-US/kb/how-stop-firefox-making-automatic-connections#w_speculative-pre-connections) | Center | Right | |  |
| [browser.aboutHomeSnippets.updateUrl](https://support.mozilla.org/en-US/kb/how-stop-firefox-making-automatic-connections#w_mozilla-content) | Cell   | Cell  | | |
| [browser.search.update](https://support.mozilla.org/en-US/kb/how-stop-firefox-making-automatic-connections#w_auto-update-checking) | Center | Right | |  |
