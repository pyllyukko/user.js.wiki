**The wiki is frozen and will be deleted soon, see https://github.com/pyllyukko/user.js/issues/220**

**Welcome to the user.js wiki!**


This Wiki is designed to explain the changes that are made by user.js and gives you a small documentation/overview of it's changes. 

:exclamation: Before you report any bug/problem or change something [please read the guidelines for contribution](https://github.com/pyllyukko/user.js/blob/master/CONTRIBUTING.md). :exclamation: 

Index
-----

* [Caching](#caching)
* [CIPHERS](#ciphers)
* [Extensions & Plugins](#extensions-&-plugins)
* [FAQ](#faq)
* [Firefox autoconnections](#firefox-autoconnections)
* [Firefox exploits & vulnerabilities](#firefox-exploits-&-vulnerabilities)
* [Firefox features and components](#firefox-features-and-components)
* [Firefox vulnerabilities](#firefox-vulnerabilities)
* [Local Dom Storage](#local-dom-storage)
* [HTML5 APIs DOM](#html5-apis-dom)
* [HTTP](#https)
* [Misc](#misc)
* [TLS HTTPS OCSP](#tls-https-ocsp)
* [UI related](#ui-related)
* [License](#license)

Caching
---------

Caching related stuff belongs in here.

CIPHERS
---------

This section tweaks the cipher suites used by Firefox. The idea is to support only the strongest ones with emphasis on forward secrecy, but without compromising compatibility with all those sites on the internet. As new crypto related flaws are discovered quite often, the cipher suites can be tweaked to mitigate these newly discovered threats.

Extensions & Plugins
---------

This section changes the addons and extensions behavior to lower the attacks e.g. against Adobe Flash. 

FAQ
---------

This answers the most frequency questions.

Firefox autoconnections
---------

This is the section which changes the auto connection behavior which is e.g. done each start from Firefox.


Firefox exploits & vulnerabilities
---------
* (**optional**) This section is to inform about known Firefox Exploits. It's not stored into the user.js.

Firefox features and components
---------

Here are settings which directly affects Firefox integrated features and components that are available for everyone. 

Local Dom Storage
---------

* (**optional**) This section is to inform about known Firefox Local DOM Storage problem which e.g. affects the Mega addon or addon developers.. 

HTML5 APIs DOM
---------

[HTML5](https://en.wikipedia.org/wiki/HTML5), [API](https://en.wikipedia.org/wiki/Application_programming_interface) aand [DOM](https://en.wikipedia.org/wiki/Document_Object_Model) related changes are done here.


HTTP
---------

HTTP related settings which hardens the stuff that is internet related.


Misc
---------

Every settings which not belongs in any of the mentioned categories. 


TLS HTTPS OCSP
---------

Hardens the TLS/HTTPS and [Online Certificate Status Protocol (OCSP)](https://en.wikipedia.org/wiki/Online_Certificate_Status_Protocol).


UI related
---------

All settings which affects the user interface of Firefox and it's behavior. 

License
---------

User.js and all of the work is [under MIT license](https://github.com/pyllyukko/user.js/blob/master/LICENSE.txt) 2016 by pyllyukko.


<ins>ToDo</ins>:
- [ ] Alphabetical order of settings/config?
- [ ] Add explanation of each category to give an overview what it change
- [ ] Add known issue tracker ID's
- [ ] Add or merge within readme/wiki the [ultimate privacy checklist](http://www.ghacks.net/2015/12/28/the-ultimate-online-privacy-test-resource-list/)
- [ ]  ... add more content
