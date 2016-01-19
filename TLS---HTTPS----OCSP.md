This category affects:
* [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) - Disable [TLS session tickets](https://www.blackhat.com/us-13/archives.html#NextGen)
* [HTTPS](https://en.wikipedia.org/wiki/HTTP)
* [OCSP](https://en.wikipedia.org/wiki/Online_Certificate_Status_Protocol) - Enforces [public key pinning](https://wiki.mozilla.org/SecurityEngineering/Public_Key_Pinning)


The following changes are made to this section:

```JavaScript
user_pref("network.stricttransportsecurity.preloadlist", true);
user_pref("security.OCSP.enabled", 1);
user_pref("security.ssl.enable_ocsp_stapling", true);
user_pref("security.OCSP.require", true);
user_pref("security.enable_tls_session_tickets", false);
user_pref("security.tls.version.min", 1);
user_pref("security.tls.version.max", 3);
user_pref("security.enable_ssl3", false);
user_pref("security.cert_pinning.enforcement_level", 2);
user_pref("security.ssl.treat_unsafe_negotiation_as_broken", true);
//user_pref("security.ssl.require_safe_negotiation", true);
user_pref("security.ssl.errorReporting.automatic", false);
```


| Pref| Explanation   | Link | Firefox Version |
| :--- | :----: | :----: | ----: |
| [network.stricttransportsecurity.preloadlist](https://wiki.mozilla.org/Privacy/Features/HSTS_Preload_List) | Cell   | Cell  | |
| [security.OCSP.enabled](https://blog.mozilla.org/security/2013/07/29/ocsp-stapling-in-firefox) | Center | Right | | 
| [security.ssl.enable_ocsp_stapling](https://blog.mozilla.org/security/2013/07/29/ocsp-stapling-in-firefox/) | Cell   | Cell  | |
| [security.OCSP.require](https://groups.google.com/forum/#!topic/mozilla.dev.security/n1G-N2-HTVA) | Center | Right | | 
| [security.enable_tls_session_ticket](https://www.blackhat.com/us-13/briefings.html#NextGen) | Cell   | Cell  | |
| [security.tls.version.min](http://kb.mozillazine.org/Security.tls.version.max) | Center | Right | | 
| [security.tls.version.max](http://kb.mozillazine.org/Security.tls.version.*) | Cell   | Cell  | |
| [security.enable_ssl3](https://support.mozilla.org/en-US/kb/enable-ssl-fix-cannot-connect-securely-error?redirectlocale=en-US&redirectslug=Firefox+cannot+connect+securely+because+the+SSL+protocol+is+disabled) | Center | Right | 34 blocked by default | 
| [security.cert_pinning.enforcement_level](https://wiki.mozilla.org/SecurityEngineering/Public_Key_Pinning#How_to_use_pinning) | Cell   | Cell  | |
| [security.ssl.treat_unsafe_negotiation_as_broken](https://wiki.mozilla.org/Security:Renegotiation#security.ssl.treat_unsafe_negotiation_as_broken) | Center | Right | | 
| [security.ssl.require_safe_negotiation](https://wiki.mozilla.org/Security:Renegotiation#security.ssl.require_safe_negotiation) | Cell   | Cell  | |
| [security.ssl.errorReporting.automatic](https://support.mozilla.org/en-US/kb/certificate-pinning-reports) | Center | Right | | 