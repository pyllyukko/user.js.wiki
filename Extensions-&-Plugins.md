This category affects:
* Everything which is (external) plugin related like [Adobe Flash](https://get.adobe.com/flashplayer/otherversions/), [Microsoft Silverlight](http://www.microsoft.com/silverlight/), ... 
* Everything which is extension related like enabling _click-to-play_ or affecting the extension behavior.


The following changes are made to this section:

```javascript
//user_pref("xpinstall.signatures.required", true);
user_pref("extensions.getAddons.cache.enabled", false);
user_pref("plugin.state.flash", 0);
user_pref("plugin.state.libgnome-shell-browser-plugin",	0);
//user_pref("media.gmp-provider.enabled", false);
user_pref("plugins.click_to_play", true);
user_pref("extensions.update.enabled", true);
user_pref("extensions.blocklist.enabled", true);
```



| Link | Pref| Value (default) | Ticket ID | Firefox Version | Deprecated since 
:--- | :--- | :----: | :----: | :----: | ----: |
| [:link:](https://github.com/pyllyukko/user.js) | [xpinstall.signatures.required](https://wiki.mozilla.org/Addons/Extension_Signing) | Cell   | Cell  | 40 | |
| :link: | [extensions.getAddons.cache.enabled](https://blog.mozilla.org/addons/how-to-opt-out-of-add-on-metadata-updates/) | | Center | Right | |  |
| :link: | [plugin.state.flash](http://kb.mozillazine.org/Flash_plugin) | Cell   | Cell  | 23 | |
| :link: | plugin.state.libgnome-shell-browser-plugin | Center | Right | |  |
| :link: | [media.gmp-provider.enabled](http://forums.mozillazine.org/viewtopic.php?p=13845077&sid=28af2622e8bd8497b9113851676846b1#p13845077) | Cell   | Cell  | | |
| :link: | [plugins.click_to_play](https://wiki.mozilla.org/Firefox/Click_To_Play) | Center | Right | |  |
| :link: | [extensions.update.enabled](https://blog.mozilla.org/addons/how-to-turn-off-add-on-updates/) | Cell   | Cell  | | |
| :link: | [extensions.blocklist.enabled](http://kb.mozillazine.org/Extensions.blocklist.enabled) | Center | Right | |  |
