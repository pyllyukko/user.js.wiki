This category affects:
* TLS
* HTTPS 
* OCSP



The following changes are made to this section:

```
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
| network.stricttransportsecurity.preloadlis | Cell   | Cell  | |
| security.OCSP.enabled | Center | Right | | 
| security.ssl.enable_ocsp_stapling | Cell   | Cell  | |
| security.OCSP.require | Center | Right | | 
| security.enable_tls_session_ticket | Cell   | Cell  | |
| security.tls.version.min | Center | Right | | 
| security.tls.version.max | Cell   | Cell  | |
| security.enable_ssl3 | Center | Right | | 
| security.cert_pinning.enforcement_level | Cell   | Cell  | |
| security.ssl.treat_unsafe_negotiation_as_broken | Center | Right | | 
| security.ssl.require_safe_negotiatio | Cell   | Cell  | |
| security.ssl.errorReporting.automatic | Center | Right | | 