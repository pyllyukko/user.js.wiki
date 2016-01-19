This category affects:
* This section is for HTTP-security related entries. This affects cookies, the user agent, referer and others.

The following changes are made to this section:

```javascript
user_pref("network.negotiate-auth.allow-insecure-ntlm-v1", false);
//user_pref("network.negotiate-auth.allow-insecure-ntlm-v1-https", false);
user_pref("security.csp.experimentalEnabled", true);
user_pref("security.csp.enable", true);
user_pref("security.sri.enable", true);
//user_pref("privacy.donottrackheader.enabled", true);
//user_pref("network.http.sendRefererHeader", 1);
user_pref("network.http.referer.spoofSource", true);
user_pref("network.http.sendSecureXSiteReferrer", false);
user_pref("network.cookie.cookieBehavior", 1);
user_pref("network.cookie.thirdparty.sessionOnly", true);
//user_pref("general.useragent.override", "Mozilla/5.0 (Windows NT 6.1; rv:31.0) Gecko/20100101 Firefox/31.0");
```



| Pref| Explanation | Link | Firefox Version | Deprecated since 
| :--- | :----: | :----: | :----: | ----: |
| [network.negotiate-auth.allow-insecure-ntlm-v1](https://bugzilla.mozilla.org/show_bug.cgi?id=828183) | Cell | Cell  | | |
| [network.negotiate-auth.allow-insecure-ntlm-v1-https](https://bugzilla.mozilla.org/show_bug.cgi?id=828183) | Center | Right | |  |
| [security.csp.experimentalEnabled](https://bugzilla.mozilla.org/show_bug.cgi?id=855326) | Cell   | Cell  | | |
| [security.csp.enable](https://developer.mozilla.org/en-US/docs/Web/Security/CSP/Introducing_Content_Security_Polic) | Center | Right | |  |
| [security.sri.enable](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) | Cell   | Cell  | | |
| [privacy.donottrackheader.enabled](https://dnt-dashboard.mozilla.org) | Center | Right | |  |
| [network.http.sendRefererHeader](http://kb.mozillazine.org/Network.http.sendRefererHeader#0) | Cell   | Cell  | | |
| [network.http.referer.spoofSource](https://bugzilla.mozilla.org/show_bug.cgi?id=822869) | Center | Right | |  |
| [network.http.sendSecureXSiteReferrer](http://kb.mozillazine.org/Network.http.sendSecureXSiteReferrer) | Cell   | Cell  | | |
| [network.cookie.cookieBehavior](http://kb.mozillazine.org/Network.cookie.cookieBehavior#1) | Center | Right | | | 
| [network.cookie.thirdparty.sessionOnly](http://kb.mozillazine.org/Network.cookie.thirdparty.sessionOnly) | Cell   | Cell  | | |
| [general.useragent.override](http://kb.mozillazine.org/About:config_entries#General.) | Center | Right | |  |