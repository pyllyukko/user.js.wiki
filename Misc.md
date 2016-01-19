This category affects:
* Every settings which not belongs in it's own section or are per-user specific preferred.   


The following changes are made to this section:

```javascript
user_pref("camera.control.face_detection.enabled", false);
//user_pref("browser.search.defaultenginename",	"DuckDuckGo");
user_pref("clipboard.autocopy",	false);
user_pref("keyword.enabled", false);
user_pref("browser.fixup.alternate.enabled", false);
user_pref("network.proxy.socks_remote_dns", true);
//user_pref("network.proxy.type", 0);
user_pref("security.mixed_content.block_active_content", true);
user_pref("security.mixed_content.block_display_content", true);
user_pref("javascript.options.methodjit.chrome", false);
user_pref("javascript.options.methodjit.content", false);
user_pref("network.jar.open-unsafe-types", false);
user_pref("security.xpconnect.plugin.unrestricted", false);
user_pref("security.fileuri.strict_origin_policy", true);
user_pref("browser.urlbar.filter.javascript", true);
//user_pref("browser.frames.enabled", false);
user_pref("javascript.options.asmjs", false);
user_pref("gfx.font_rendering.opentype_svg.enabled", false);
user_pref("media.video_stats.enabled", false);
```



| Pref| Explanation | Link | Firefox Version | Deprecated since
| :--- | :----: | :----: | :----: | ----: |
| camera.control.face_detection.enabled | Cell | Cell  | | |
| [browser.search.defaultenginename](https://support.mozilla.org/en-US/questions/948134) | DuckDuckGo search engine (optional)| Right | |  |
| [clipboard.autocopy](http://kb.mozillazine.org/Clipboard.autocopy) | Cell   | Cell  | | |
| [keyword.enabled](http://kb.mozillazine.org/Keyword.enabled#Caveats) | Center | Right | |  |
| [browser.fixup.alternate.enabled](http://www-archive.mozilla.org/docs/end-user/domain-guessing.html) | Cell | Cell  | | |
| [network.proxy.socks_remote_dns](https://trac.torproject.org/projects/tor/wiki/doc/TorifyHOWTO/WebBrowsers) | Center | Right | |  |
| [network.proxy.type](http://kb.mozillazine.org/Network.proxy.type) | Cell   | Cell  | | |
| [security.mixed_content.block_active_content](https://developer.mozilla.org/en-US/docs/Site_Compatibility_for_Firefox_23#Non-SSL_contents_on_SSL_pages_are_blocked_by_default) | Center | Right | |  |
| [security.mixed_content.block_display_content](https://blog.mozilla.org/tanvi/2013/04/10/mixed-content-blocking-enabled-in-firefox-23/) | Cell   | Cell  | 23 | |
| [javascript.options.methodjit.chrome](https://secure.wikimedia.org/wikibooks/en/wiki/Grsecurity/Application-specific_Settings#Firefox_.28or_Iceweasel_in_Debian.29) | Center | Right | | | 
| [javascript.options.methodjit.content](https://secure.wikimedia.org/wikibooks/en/wiki/Grsecurity/Application-specific_Settings#Firefox_.28or_Iceweasel_in_Debian.29) | Cell   | Cell  | | |
| [network.jar.open-unsafe-types](http://kb.mozillazine.org/Network.jar.open-unsafe-types) | Center | Right | | | 
| [security.xpconnect.plugin.unrestricted](http://forums.mozillazine.org/viewtopic.php?f=7&t=153889) | Disable Scripting of Plugins by JavaScript | Cell  | | |
| [security.fileuri.strict_origin_policy](http://kb.mozillazine.org/Security.fileuri.strict_origin_policy) | Center | Right | |  |
| [browser.urlbar.filter.javascript](http://kb.mozillazine.org/Browser.urlbar.filter.javascrip) | Cell   | Cell  | | |
| [browser.frames.enabled](https://bugzilla.mozilla.org/show_bug.cgi?id=729030) | Center | Right | |  |
| [javascript.options.asmjs](https://www.mozilla.org/en-US/security/advisories/mfsa2015-29/) | Cell   | Cell  | | |
| [gfx.font_rendering.opentype_svg.enabled](https://wiki.mozilla.org/SVGOpenTypeFonts) | Center | Right | |  |
| [media.video_stats.enabled](https://bugzil.la/654550) | Center | Right | | |