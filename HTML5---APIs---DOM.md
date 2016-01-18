This categorie affects:
* HTML5 related options like _media.peerconnection.enabled_
* API's (like _beacon_ which is introduced in Firefox API)
* DOM related options like everything with _dom.*_ under about:config.


The following changes are made to this section:

```
user_pref("geo.enabled", false);
user_pref("media.peerconnection.ice.default_address_only", true);
user_pref("media.peerconnection.enabled", false);
user_pref("media.navigator.enabled", false);
user_pref("dom.battery.enabled", false);
user_pref("dom.telephony.enabled", false);
user_pref("beacon.enabled", false);
user_pref("dom.event.clipboardevents.enabled", false);
user_pref("dom.enable_performance", false);
user_pref("media.webspeech.recognition.enable",	false);
user_pref("media.getusermedia.screensharing.enabled", false);
user_pref("device.sensors.enabled", false);
user_pref("browser.send_pings",	false);
user_pref("browser.send_pings.require_same_host", true);
//user_pref("dom.indexedDB.enabled", true);
user_pref("dom.gamepad.enabled", false);
user_pref("dom.vr.enabled", false);
user_pref("dom.webnotifications.enabled", false);
user_pref("webgl.disabled", true);
//user_pref("pdfjs.enableWebGL", false);
```



| Pref| Explanation | Link | Firefox Version |
| :--- | :----: | :----: | ----: |
| [geo.enabled](http://www.mozilla.org/en-US/firefox/geolocation/) | Cell   | Cell  | |
| media.peerconnection.ice.default_address_only | Center | Right | | 
| media.peerconnection.enabled | Cell   | Cell  | |
| media.navigator.enabled | Center | Right | | 
| dom.battery.enabled | Cell   | Cell  | |
| dom.telephony.enabled | Center | Right | | 
| beacon.enabled | Cell   | Cell  | |
| dom.event.clipboardevents.enabled | Center | Right | | 
| dom.enable_performance | Cell   | Cell  | |
| media.webspeech.recognition.enable | Center | Right | | 
| media.getusermedia.screensharing.enabled | Cell   | Cell  | |
| device.sensors.enabled | Center | Right | | 
| browser.send_pings | Cell   | Cell  | |
| browser.send_pings.require_same_host | Center | Right | | 
| dom.indexedDB.enabled | Cell   | Cell  | |
| dom.gamepad.enabled | Center | Right | | 
| dom.vr.enabled | Cell   | Cell  | |
| dom.webnotifications.enabled | Center | Right | | 
| webgl.disabled| Center | Right | | 
| pdfjs.enableWebG | Center | Right | | 