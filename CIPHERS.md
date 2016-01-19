:exclamation: Since Firefox 32 [most of the weak ciphers are removed](https://bugzilla.mozilla.org/show_bug.cgi?id=799007) which makes most of the changes obsolete and are only persistent in case of you use an outdated release :exclamation: 

This category affects:
* [Cipher security](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS/TLS_Cipher_Suite_Discovery) in Firefox to harden against known attacks.


How can I test/debug?


```HTML
tshark -t ad -n -i wlan0 -T text -V -R ssl.handshake
```


The following changes are made to this section:

```javascript
user_pref("security.ssl3.rsa_null_sha", false);
user_pref("security.ssl3.rsa_null_md5", false);
user_pref("security.ssl3.ecdhe_rsa_null_sha", false);
user_pref("security.ssl3.ecdhe_ecdsa_null_sha", false);
user_pref("security.ssl3.ecdh_rsa_null_sha", false);
user_pref("security.ssl3.ecdh_ecdsa_null_sha", false);
user_pref("security.ssl3.rsa_seed_sha", false);
user_pref("security.ssl3.rsa_rc4_40_md5", false);
user_pref("security.ssl3.rsa_rc2_40_md5", false);
user_pref("security.ssl3.rsa_1024_rc4_56_sha", false);
user_pref("security.ssl3.rsa_camellia_128_sha", false);
user_pref("security.ssl3.ecdhe_rsa_aes_128_sha", false);
user_pref("security.ssl3.ecdhe_ecdsa_aes_128_sha", false);
user_pref("security.ssl3.ecdh_rsa_aes_128_sha", false);
user_pref("security.ssl3.ecdh_ecdsa_aes_128_sha", false);
user_pref("security.ssl3.dhe_rsa_camellia_128_sha", false);
user_pref("security.ssl3.dhe_rsa_aes_128_sha", false);
user_pref("security.ssl3.ecdh_ecdsa_rc4_128_sha", false);
user_pref("security.ssl3.ecdh_rsa_rc4_128_sha", false);
user_pref("security.ssl3.ecdhe_ecdsa_rc4_128_sha", false);
user_pref("security.ssl3.ecdhe_rsa_rc4_128_sha", false);
user_pref("security.ssl3.rsa_rc4_128_md5", false);
user_pref("security.ssl3.rsa_rc4_128_sha", false);
user_pref("security.tls.unrestricted_rc4_fallback", false);
user_pref("security.ssl3.dhe_dss_des_ede3_sha", false);
user_pref("security.ssl3.dhe_rsa_des_ede3_sha", false);
user_pref("security.ssl3.ecdh_ecdsa_des_ede3_sha", false);
user_pref("security.ssl3.ecdh_rsa_des_ede3_sha", false);
user_pref("security.ssl3.ecdhe_ecdsa_des_ede3_sha", false);
user_pref("security.ssl3.ecdhe_rsa_des_ede3_sha", false);
user_pref("security.ssl3.rsa_des_ede3_sha", false);
user_pref("security.ssl3.rsa_fips_des_ede3_sha", false);
user_pref("security.ssl3.ecdh_rsa_aes_256_sha", false);
user_pref("security.ssl3.ecdh_ecdsa_aes_256_sha", false);
user_pref("security.ssl3.rsa_camellia_256_sha", false);
user_pref("security.ssl3.ecdhe_rsa_aes_256_sha", true);
user_pref("security.ssl3.ecdhe_ecdsa_aes_256_sha", true);
user_pref("security.ssl3.ecdhe_ecdsa_aes_128_gcm_sha256", true);
user_pref("security.ssl3.ecdhe_rsa_aes_128_gcm_sha256", true);
user_pref("security.ssl3.dhe_rsa_camellia_256_sha", false);
user_pref("security.ssl3.dhe_rsa_aes_256_sha", false);
user_pref("security.ssl3.dhe_dss_aes_128_sha", false);
user_pref("security.ssl3.dhe_dss_aes_256_sha", false);
user_pref("security.ssl3.dhe_dss_camellia_128_sha", false);
user_pref("security.ssl3.dhe_dss_camellia_256_sha", false);
user_pref("security.ssl3.rsa_aes_256_sha", true);
user_pref("security.ssl3.rsa_aes_128_sha", true);
```



| Pref| Explanation   | Link | Firefox Version | Deprecated since 
| :--- | :----: | :----: | :----: |----: |
| security.ssl3.rsa_null_sha | Cell   | Cell  | | |
| security.ssl3.rsa_null_md5 | Center | Right | |  |
| security.ssl3.ecdhe_rsa_null_sha | Cell   | Cell  | | |
| security.ssl3.ecdhe_ecdsa_null_sha | Center | Right | |  |
| security.ssl3.ecdh_rsa_null_sha | Cell   | Cell  | | |
| security.ssl3.ecdh_ecdsa_null_sha | Center | Right | |  |
| security.ssl3.rsa_seed_sha | Cell   | Cell  | | |
| security.ssl3.rsa_rc4_40_md5 | Center | Right | |  |
| security.ssl3.rsa_rc2_40_md5 | Cell   | Cell  | | |
| security.ssl3.rsa_1024_rc4_56_sha | Center | Right | |  |
| security.ssl3.rsa_camellia_128_sha | Cell   | Cell  | | |
| security.ssl3.ecdhe_rsa_aes_128_sha | Center | Right | |  |
| security.ssl3.ecdhe_ecdsa_aes_128_sha | Cell   | Cell  | | |
| security.ssl3.ecdh_rsa_aes_128_sha | Center | Right | |  |
| security.ssl3.ecdh_ecdsa_aes_128_sha | Cell   | Cell  | | |
| security.ssl3.dhe_rsa_camellia_128_sha | Center | Right | |  |
| security.ssl3.dhe_rsa_aes_128_sha | Cell   | Cell  | | |
| security.ssl3.ecdh_ecdsa_rc4_128_sha | Center | Right | |  |
| security.ssl3.ecdh_rsa_rc4_128_sha | Cell   | Cell  | | |
| security.ssl3.ecdhe_ecdsa_rc4_128_sha | Center | Right | |  |
| security.ssl3.ecdhe_rsa_rc4_128_sha | Cell   | Cell  | | |
| security.ssl3.rsa_rc4_128_md5 | Center | Right | |  |
| security.ssl3.rsa_rc4_128_sh | Cell   | Cell  | | |
| security.tls.unrestricted_rc4_fallback | Center | Right | |  |
| security.ssl3.dhe_dss_des_ede3_sha | Cell   | Cell  | | |
| security.ssl3.dhe_rsa_des_ede3_sha | Center | Right | |  |
| security.ssl3.ecdh_ecdsa_des_ede3_sha | Cell   | Cell  | | |
| security.ssl3.ecdh_rsa_des_ede3_sha | Center | Right | |  |
| security.ssl3.ecdhe_ecdsa_des_ede3_sha | Cell   | Cell  | | |
| security.ssl3.ecdhe_rsa_des_ede3_sha | Center | Right | |  |
| security.ssl3.rsa_des_ede3_sha | Cell   | Cell  | | |
| security.ssl3.rsa_fips_des_ede3_sha | Center | Right | |  |
| security.ssl3.ecdh_rsa_aes_256_sha | Cell   | Cell  | | |
| security.ssl3.ecdh_ecdsa_aes_256_sha | Center | Right | |  |
| security.ssl3.rsa_camellia_256_sha | Cell   | Cell  | | |
| security.ssl3.ecdhe_rsa_aes_256_sha | Center | Right | |  |
| security.ssl3.ecdhe_ecdsa_aes_256_sh | Cell   | Cell  | | |
| security.ssl3.ecdhe_ecdsa_aes_128_gcm_sha256 | Center | Right | |  |
| security.ssl3.ecdhe_rsa_aes_128_gcm_sha256 | Cell   | Cell  | | |
| security.ssl3.dhe_rsa_camellia_256_sha | Center | Right | |  |
| security.ssl3.dhe_rsa_aes_256_sha | Cell   | Cell  | | |
| security.ssl3.dhe_dss_aes_128_sha | Center | Right | |  |
| security.ssl3.dhe_dss_aes_256_sha | Cell   | Cell  | | |
| security.ssl3.dhe_dss_camellia_128_sha | Center | Right | |  |
| security.ssl3.dhe_dss_camellia_256_sh | Cell   | Cell  | | |
| security.ssl3.rsa_aes_256_sha | Center | Right | |  |
| security.ssl3.rsa_aes_128_sha | Cell   | Cell  | | |

**Research**:
* [Mozilla Wiki Server Side TLS](https://wiki.mozilla.org/Security/Server_Side_TLS)
* [Security in Mozilla Firefox](https://developer.mozilla.org/en-US/Firefox/Releases/2/Security_changes)
* [Bug 934663 - Change set of cipher suites enabled by default in Gecko to match cipher suite proposal ](https://bugzilla.mozilla.org/show_bug.cgi?id=934663)