The "xmlconnect" is a possibility inside Magento to access the store functionality with a XML API. If that API is used and the FACT-Finder extension is enabled, it will also "inject its functionality" and return the products from FACT-Finder. This is done inside the [`Flagbit_FactFinder_Handler_Search`](https://github.com/Flagbit/Magento-FACTFinder/blob/master/src/app/code/community/Flagbit/FactFinder/Model/Handler/Search.php#L47) class at the `_collectParams` method.

More information about Magento's XMLConnect API:
* <http://stackoverflow.com/questions/7921695/magento-xmlconnect-what-is-it-and-how-can-i-use-it>
* <http://stackoverflow.com/questions/16085352/why-does-xmlconnect-depend-on-so-many-modules>
* <http://inchoo.net/ecommerce/magento/develop-your-own-magento-mobile-application/>