The fallback mechanism is completly implemented at the helper class [`Flagbit_FactFinder_Helper_Search`](https://github.com/Flagbit/Magento-FACTFinder/blob/master/src/app/code/community/Flagbit/FactFinder/Helper/Search.php). 

There you'll find the method `registerFailedAttempt` which is only called from the [Search Handler](https://github.com/Flagbit/Magento-FACTFinder/blob/master/src/app/code/community/Flagbit/FactFinder/Model/Handler/Search.php), that means that only search requests will be considered to count failing connections.

That method will load the previous registered from the cache using the method `_loadFailedAttempts` and then remove entries that are older then 3 minutes using the method `_removeOldEntries`. Afterwards it will add the current timestamp in minutes as we don't need it more precisely.
At the last step it'll check if there are more then three entries within that register array. If so, the fallback mode will be enabled for the configured amount of time. This is done by saving the timestamp when the next attempts should be made into the Magento cache.

The control whether a FF functionalities should be used or not is completely inside that helper class at the method `getIsEnabled`. If the fallback mechanism is active and the fallback mode is currently active it will always return `false` so the extension code won't be used at all - instead the default Magento functionality will be used again.

With every request the helper will of course check, if the next-attempt timestamp is passed. If so the fallback mode is deactivated again.