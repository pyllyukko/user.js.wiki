**Welcome to the user.js wiki!**


This Wiki is designed to explain the changes that are made by user.js and gives you a small documentation/overview of it's changes. 

:exclamation: Before you report any bug/problem or change something [please read the guidelines for contribution](https://github.com/pyllyukko/user.js/blob/master/CONTRIBUTING.md). :exclamation: 

Index
-----

* [Caching](#caching)
* [CIPHERS](#ciphers)
* [Extensions & Plugins](#extensions-&-plugins)
* [Firefox autoconnections](#firefox-autoconnections)
* [Firefox exploits](#firefox-exploits)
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

This section lowers the attacks against weak Ciphers (like e.g. [RC4](https://blog.mozilla.org/security/2015/09/11/deprecating-the-rc4-cipher/)). 

Extensions & Plugins
---------

This section changes the addons and extensions behavior to lower the attacks e.g. against Adobe Flash. 


Firefox autoconnections
---------

This is the section which changes the auto connection behavior which is e.g. done each start from Firefox.


Firefox exploits
---------
* (**optional**) This section is to inform about known Firefox Exploits. It's not stored into the user.js.

Firefox features and components
---------

Here are settings which directly affects Firefox integrated features and components that are available for everyone. 

Firefox vulnerabilities
---------
* (**optional**) This section is to inform about known Firefox vulnerabilities. It's not stored into the user.js.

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



ToDo:
* Alphabetical order (but not for category since it should stick with user.js entry's)
* Add explanation of each category to give an overview
* Add issue tracker ID + obsolete warnings to tables
* ... add more content
