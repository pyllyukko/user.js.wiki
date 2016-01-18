This category affects:
* Firefox wants to (at startup) connect to some services, this is _fixed_ in this category. It also _corrects_ DNS related problems, prefetch search suggestion made connections which possible harms your browser security due known leaks.

The following changes are made to this section:

```
user_pref("network.prefetch-next",		false);
user_pref("browser.search.geoip.url",		"");
user_pref("network.dns.disablePrefetch",		true);
user_pref("network.dns.disablePrefetchFromHTTPS",		true);
user_pref("network.predictor.enabled",		false);
user_pref("network.seer.enabled",		false);
user_pref("browser.search.suggest.enabled",		false);
user_pref("browser.urlbar.suggest.searches",		false);
user_pref("browser.casting.enabled",		false);
user_pref("media.gmp-gmpopenh264.enabled",		false);
user_pref("media.gmp-manager.url",		"");
user_pref("network.http.speculative-parallel-limit",		0);
user_pref("browser.aboutHomeSnippets.updateUrl",		"");
user_pref("browser.search.update",		false);
```



| Pref| Explanation   | Link | Firefox Version |
| :--- | :----: | :----: | ----: |
| Cell | Cell   | Cell  | |
| Left | Center | Right | | 
