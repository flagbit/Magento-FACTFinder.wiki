With the extension it is possible to use a separate FACT-Finder database beside the product data base. This can be necessary if there is another system or another source that provides information around your product, like a blog or service pages etc. This content can be searched and displayed with the extension as well. It is even possible to search several content channels at once.

As a **precondition** all the necessary content must be exported from that system and imported into a separate channel of the the same FACT-Finder service. Afterwards you just need to [specify the secondary channel names at the configuration](https://github.com/Flagbit/Magento-FACTFinder/wiki/Configuration#secondary-channel) and customize the result templates (see below).

This are key-features of the "secondary search" feature:
- all search requests to the shop are done parallel to these two FACT-Finder channels
- suggest can show suggestions from both sources
- the secondary result is completely passed through to the templates / outside the extension, so everything could be realized with it

## Customize the result templates
The template for the secondary search result is very basic and should be customized before using it. The default template can be found at [app/design/frontend/base/default/template/factfinder/secondaryresult.phtml](https://github.com/Flagbit/Magento-FACTFinder/blob/master/src/app/design/frontend/base/default/template/factfinder/secondaryresult.phtml) with a rudimentary usage of the given object.

Having a look on the [used block class "Secondaryresult.php"](https://github.com/Flagbit/Magento-FACTFinder/blob/master/src/app/code/community/Flagbit/FactFinder/Block/Secondaryresult.php) shows you that it's possible to get the complete search-result-adapter from the underlying library which can be used to show the ASN, sorting etc. Normally it will just necessary to show the top results and that's it.

Of course it's a bigger effort to get the wished search-result layout and design, but actually there is no standard way.


## Add secondary suggestions
Getting the suggestions from the secondary channels into the shop is easier. You just need to enable [the suggest proxy](https://github.com/Flagbit/Magento-FACTFinder/wiki/Configuration#use-proxy-for-suggest) and that's it.
Customizing suggest is possible by overwriting and modifying the script [app/design/frontend/base/default/template/factfinder/form.advancedsuggest68.phtml](https://github.com/Flagbit/Magento-FACTFinder/blob/master/src/app/design/frontend/base/default/template/factfinder/form.advancedsuggest68.phtml). For a merged suggest result the variable `data[0].channel` is set for each item, which is not the case by default.