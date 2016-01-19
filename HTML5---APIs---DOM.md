This categorie affects:
* HTML5 related options like _media.peerconnection.enabled_
* API's (like _beacon_ which is introduced in Firefox API)
* DOM related options like everything with _dom.*_ under about:config.


The following changes are made to this section:

```javascript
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



| Pref| Explanation | Link | Firefox Version | Deprecated since 
| :--- | :----: | :----: | :----: | ----: |
| [geo.enabled](http://www.mozilla.org/en-US/firefox/geolocation/) | Cell   | Cell  | | |
| [media.peerconnection.ice.default_address_only](https://wiki.mozilla.org/Media/WebRTC/Privacy) | Center | Right | |  |
| [media.peerconnection.enabled](https://wiki.mozilla.org/Media/WebRTC/Privacy) | Cell   | Cell  | | |
| [media.navigator.enabled](https://wiki.mozilla.org/Media/getUserMedia) | Center | Right | |  |
| [dom.battery.enabled](https://developer.mozilla.org/en-US/docs/Web/API/BatteryManager) | Cell   | Cell  | | |
| [dom.telephony.enabled](https://wiki.mozilla.org/WebAPI/Security/WebTelephony) | Center | Right | |  |
| [beacon.enabled](https://developer.mozilla.org/en-US/docs/Web/API/navigator.sendBeacon) | Cell   | Cell  | | |
| [dom.event.clipboardevents.enabled](https://developer.mozilla.org/en-US/docs/Mozilla/Preferences/Preference_reference/dom.event.clipboardevents.enabled) | Center | Right | |  |
| [dom.enable_performance](https://wiki.mozilla.org/Security/Reviews/Firefox/NavigationTimingAPI) | Cell   | Cell  | | |
| [media.webspeech.recognition.enable](https://wiki.mozilla.org/HTML5_Speech_API) | Center | Right | | | 
| [media.getusermedia.screensharing.enabled](https://mozilla.github.io/webrtc-landing/gum_test.html) | Cell | Cell  | | |
| [device.sensors.enabled](https://wiki.mozilla.org/Sensor_API) | Center | Right | |  |
| [browser.send_pings](http://kb.mozillazine.org/Browser.send_pings) | Cell   | Cell  | | |
| [browser.send_pings.require_same_host](http://kb.mozillazine.org/Browser.send_pings.require_same_host) | Center | Right | |  |
| [dom.indexedDB.enabled](http://www.w3.org/TR/gamepad/) | Cell   | Cell  | | |
| [dom.gamepad.enabled](https://developer.mozilla.org/en-US/Firefox/Releases/36#Interfaces.2FAPIs.2FDOM) | Center | Right | |  |
| [dom.vr.enabled](https://developer.mozilla.org/en-US/Firefox/Releases/36#Interfaces.2FAPIs.2FDOM) | Cell   | Cell  | | |
| [dom.webnotifications.enabled](https://developer.mozilla.org/en-US/docs/Web/API/notification) | Center | Right | |  |
| [webgl.disabled](http://www.contextis.com/resources/blog/webgl-new-dimension-browser-exploitation/) | Center | Right | |  |
| pdfjs.enableWebGL | Center | Right | |  |