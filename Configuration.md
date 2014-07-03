After returning to the admin interface, you need to configure the FACT-Finder module for service by switching to the Magento configuration interface, which may be found in the menu under System -> Configuration [4].

A new item has been added within the configuration area to the catalogue section in the menu on the left side of the window. After choosing the FACT-Finder tab in the catalogue section, the following window will be displayed [5].

![image:accessing magento fact-finder extension configuration](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/master/documentation/images/config-overview.png)

Each of the options shown will be treated separately in the following section. After all options have been properly set, save the configuration by clicking on “Save Config” in the upper right corner of the form.

_[4]: During installation, the module adds new access rights to the system. If the configuration utility or the FACT-Finder area within the utility are not displayed, you may need to log out and log back into the admin interface, because the system reloads the configuration data during the login process._

_[5]: Depending on the settings, the option group “General Settings” may be closed. Open the option group by clicking on the green bar._


## Using the new options

At this point, the installation has already been completed; you may now take advantage of FACT-Finder’s new capabilities. In the following, each of the configuration options will be described briefly below.

### Access Data

![magento fact-finder extension configure access data](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/master/documentation/images/config-access.png)

**Enabled**
* Shows whether the FACT-Finder module is currently active or not. With multi-store systems, it may be activated for certain areas and deactivated in others. When enabling the module, a basic module test will be performed, such as checks regarding incompatibilities with other modules.

**Server URL** [6]
* URL of the FACT-Finder server, for example "magento.fact-finder.de".

**Server Port** [6]
* Server port of the FACT-Finder server, such as "80" (which is the default for the most FACT-Finder instances)

**Context Name** [6]
* Search context for the current shop. Each store view normally has its own search context.

**User Name**
* User name for communicating with the FACT-Finder server. 

**Password**
* Password for communicating with the FACT-Finder server.

**Primary Channel**
* Multiple search indexes may be stored within one FACT-Finder server. Each channel offers access to one of those indexes.

**Secondary Channel**
* It is possible to search in several channels at once (more information about that at [[Secondary Search]]). To add more then one channel here, you can just separate them by semicolon.
Please consider, that using the secondary also in suggest needs the suggest-proxy to be activated (see below).

**Language**
* During transmission of search results, the FACT-Finder system may also transfers text information. The Language input box permits selecting the language for this text. If no language is selected, FACT-Finder will automatically provide the language which is preferred by the browser.

**Authentication Type**
* The Authentication Type defines the security level during transmission of FACT-Finder information between the shop’s web server and the FACT-Finder server. It is recommended to select the level “advanced”. The level must correspond to the configuration in FACT-Finder.

**Advanced Authentication Prefix**
* Security key for transmissions between the web server and the FACT-Finder server. Only applies for authentication type "advanced", and must correspond to the setting on FACT-Finder pages.

**Advanced Authentication Postfix**
* Second security key for transmissions similar to the prefix.

_[6]: If you get only a URL as access data, the most data can be extracted from there. For example you get `http://example.fact-finder.com:8081/yourshopname/Management.ff` then the **Server-URL** is "example.fact-finder.com", **Server-Port** is "8081" (if none is specified it's "80") and the **Context name** is "yourshopname"_


### Fallback Configuration

![magento fact-finder extension configure access data](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/master/documentation/images/config-fallback.png)

**Use Fallback**
* If this option is activated, the Magento built-in search will be used as soon as FACT-Finder is not reachable after 3 attempts within a minute. This option should only be activated if the built-in search works.

**Minutes before next attempt**
* This options specifies amount of time that has to be passed, after the module will try to contact FACT-Finder again.

...work in progress...