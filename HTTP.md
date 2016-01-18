This category affects:
* This section is for HTTP-security related entries. This affects cookies, the user agent, referer and others.

The following changes are made to this section:

```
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



| Pref| Explanation   | Link | Firefox Version |
| :--- | :----: | :----: | ----: |
| network.negotiate-auth.allow-insecure-ntlm-v1 | Cell   | Cell  | |
| network.negotiate-auth.allow-insecure-ntlm-v1-https | Center | Right | | 
| security.csp.experimentalEnabled | Cell   | Cell  | |
| security.csp.enable | Center | Right | | 
| security.sri.enable | Cell   | Cell  | |
| privacy.donottrackheader.enabled | Center | Right | | 
| network.http.sendRefererHeader | Cell   | Cell  | |
| network.http.referer.spoofSource | Center | Right | | 
| network.http.sendSecureXSiteReferre | Cell   | Cell  | |
| network.cookie.cookieBehavior | Center | Right | | 
| network.cookie.thirdparty.sessionOnly | Cell   | Cell  | |
| general.useragent.override | Center | Right | | 