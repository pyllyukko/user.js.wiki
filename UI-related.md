This category affects:
* Everything which changes the Browser UI behavior like plugin update notification.
* Don't [suggest any URLs](http://kb.mozillazine.org/Browser.urlbar.maxRichResults) while typing at the address bar.


The following changes are made to this section:



```JavaScript
//user_pref("dom.event.contextmenu.enabled", false);
user_pref("browser.download.folderList", 2);
user_pref("browser.download.useDownloadDir", false);
user_pref("browser.newtabpage.enabled", false);
user_pref("browser.newtab.url", "about:blank");
user_pref("plugins.update.notifyUser", true);
user_pref("plugins.hide_infobar_for_outdated_plugin", false);
user_pref("security.warn_entering_weak", true);
user_pref("network.IDN_show_punycode", true);
user_pref("browser.urlbar.autoFill", false);
user_pref("browser.urlbar.autoFill.typed", false);
user_pref("browser.urlbar.maxRichResults", 0);
user_pref("layout.css.visited_links_enabled", false);
user_pref("browser.urlbar.autocomplete.enabled", false);
user_pref("signon.autofillForms", false);
user_pref("browser.shell.checkDefaultBrowser", false);
user_pref("security.ssl.warn_missing_rfc5746", 1):
user_pref("security.ask_for_password", 0);
```


| Pref| Explanation   | Link | Firefox Version | Deprecated since
| :--- | :----: | :----: | :----: | ----: |
| [dom.event.contextmenu.enabled](http://kb.mozillazine.org/About:config_entries) | Cell   | Cell  | | |
| [browser.download.folderList](https://developer.mozilla.org/en-US/docs/Download_Manager_preferences) | Center | Right | |  |
| [browser.download.useDownloadDir](https://developer.mozilla.org/en/Download_Manager_preferences) | Cell | Cell  | | |
| [browser.newtabpage.enabled](https://wiki.mozilla.org/Privacy/Reviews/New_Tab) | Center | Right | |  |
| [browser.newtab.url](https://support.mozilla.org/en-US/kb/new-tab-page-show-hide-and-customize-top-sites#w_how-do-i-turn-the-new-tab-page-off) | Cell | Cell  | | |
| [plugins.update.notifyUser](https://wiki.mozilla.org/Firefox3.6/Plugin_Update_Awareness_Security_Review) | Center | Right | |  |
| [plugins.hide_infobar_for_outdated_plugin](http://forums.mozillazine.org/viewtopic.php?f=8&t=2490287) | Cell | Cell  | 35 |  |
| [security.warn_entering_weak](http://kb.mozillazine.org/About:config_entries#Security.) | Cell   | Cell  | | |
| [network.IDN_show_punycode](http://kb.mozillazine.org/Network.IDN_show_punycode) | Cell   | Cell  | | |
| [browser.urlbar.autoFill](http://kb.mozillazine.org/About:config_entries#Browser) | Center | Right | |  |
| [browser.urlbar.autoFill.typed](http://kb.mozillazine.org/Inline_autocomplete) | Cell   | Cell  | | |
| [browser.urlbar.maxRichResult](http://kb.mozillazine.org/Browser.urlbar.maxRichResults) | Center | Right | | |
| [layout.css.visited_links_enabled](https://blog.mozilla.org/security/2010/03/31/plugging-the-css-history-leak/) | Cell | Cell  | | |
| [browser.urlbar.autocomplete.enabled](http://kb.mozillazine.org/Disabling_autocomplete_-_Firefox#Firefox_3.5) | Center | Right | |  |
| [signon.autofillForms](http://kb.mozillazine.org/Signon.autofillForms) | Cell   | Cell  | | |
| [browser.shell.checkDefaultBrowser](http://kb.mozillazine.org/About:config_entries#Browser.) | Center | Right | |  |
| [security.ssl.warn_missing_rfc5746](https://developer.mozilla.org/en/Preferences/Mozilla_preferences_for_uber-geeks) | Cell   | Cell  | | |
| [security.ask_for_password](http://kb.mozillazine.org/About:config_entries#Security.) | Center | Right | |  |
