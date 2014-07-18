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

#### Enabled
Shows whether the FACT-Finder module is currently active or not. With multi-store systems, it may be activated for certain areas and deactivated in others. When enabling the module, a basic module test will be performed, such as checks regarding incompatibilities with other modules.

#### Server URL [6]
URL of the FACT-Finder server, for example "magento.fact-finder.de".

#### Server Port [6]
Server port of the FACT-Finder server, such as "80" (which is the default for the most FACT-Finder instances)

#### Context Name [6]
Search context for the current shop. Each store view normally has its own search context.

#### User Name
User name for communicating with the FACT-Finder server. 

#### Password
Password for communicating with the FACT-Finder server. It can be changed at the FACT-Finder Management interface.

#### Primary Channel
Multiple search indexes may be stored within one FACT-Finder server. Each channel offers access to one of those indexes.

#### Secondary Channel
It is possible to search in several channels at once (more information about that at [[Secondary Search]]). To add more then one channel here, you can just separate them by semicolon.
Please consider, that using the secondary also in suggest needs the suggest-proxy to be activated (see below).

#### Language
During transmission of search results, the FACT-Finder system may also transfers text information. The Language input box permits selecting the language for this text. If no language is selected, FACT-Finder will automatically provide the language which is preferred by the browser.

#### Authentication Type
The Authentication Type defines the security level during transmission of FACT-Finder information between the shop’s web server and the FACT-Finder server. It is recommended to select the level “advanced”. The level must correspond to the configuration in FACT-Finder.

#### Advanced Authentication Prefix
Security key for transmissions between the web server and the FACT-Finder server. Only applies for authentication type "advanced", and must correspond to the setting on FACT-Finder pages.

#### Advanced Authentication Postfix
Second security key for transmissions similar to the prefix.

_[6]: If you get only a URL as access data, the most data can be extracted from there. For example you get `http://example.fact-finder.com:8081/yourshopname/Management.ff` then the **Server-URL** is "example.fact-finder.com", **Server-Port** is "8081" (if none is specified it's "80") and the **Context name** is "yourshopname"_


### Fallback Configuration

![magento fact-finder extension configure access data](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/master/documentation/images/config-fallback.png)

#### Use Fallback
If this option is activated, the Magento built-in search will be used as soon as FACT-Finder is not reachable after 3 attempts within a minute. This option should only be activated if the built-in search works.

#### Minutes before next attempt
This options specifies amount of time that has to be passed, after the module will try to contact FACT-Finder again.


### Export Configuration

![magento fact-finder extension configure export](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/master/documentation/images/config-export.png)

#### Export Images and Deeplinks
Determines whether images or deeplinks should be determined during the export and whether they should be transferred to FACT-Finder. This allows the automatic completion to display images and direct links to the results of the current search during the entry. However, this option may lead to a higher use of the server’s capacity during the export.

#### Size of Suggest Images
Enter the desired edge length of the Suggest images in pixels. During the export a version of the images in that size will be created inside Magento. If you do not want them to be resized enter "0".

#### Type of Suggest images
There are several types of images inside Magento that can be defined differently for each product. With this option it's possible to specify which type should be used for Suggest.

### Track product clicks
If enabled click tracking is done on the search result pages.

#### Track "Add to cart" Events
Determines whether information should be collected and transferred to FACT-Finder telling which products the users put into the shopping basket. This can be used to improve the search results and can also be used to generate the up-selling and cross-selling data.

#### Track checkout
Similar to the "cart" events this option determines whether the sold products information are collected and sent to FACT-Finder.
WARNING: For the transmission of products sold to FACT-Finder, the Magento-CronJob mechanism must be working. In the following, you will find an explanation of how to install it.

#### Attributes
At the Store View level it is possible to add certain attributes to the export. Please be careful with deleting them again as the FACT-Finder might not work any more. To handle that it is necessary to reconfigure the FACT-Finder field settings.


### General Config Data

#### Product Identifier
Determines whether the entity id or the SKU is used to load the products from the database. Using the entity id is recommended, but not if they change a lot for example because of frequent automated product imports. In such cases prefer the SKU which should be more static.

#### Redirect to product details page for single results
If enabled there won't be a search result with one product any more. Instead the extension will redirect to the details page.

#### Use Proxy for Suggest
By default (if this option is not enabled) the browser of the user will connect directly to the FACT-Finder service to fetch the suggest results. However if this makes problems (e.g. the FACT-Finder service is only reachable from the shop-server) the proxy can be enabled. In this case the Suggest requests will be sent to the shop server which redirects them to FACT-Finder.
This option must also be enabled if secondary channels need to be considered for Suggest results, as the proxy merges the two suggest results.

#### Internal IPs
It's possible to define internal IP addresses. Search requests from these IPs will be logged as "internal" requests, which causes the optimization to ignore such requests and the logfile analysis can also differ between these types.

#### Debug Log
If enabled a logfile will be written from the extension.


//... work in progress...