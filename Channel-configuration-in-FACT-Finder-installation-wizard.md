## Importing Products
### Configure fields in FACT-Finder installation wizard
  
#### Step 5 of installation wizard
At page 5 of installation wizard you are asked to configure the magento product attributes. Activate all attributes which should be imported to FACT-Finders database. In searchable column you should activate all product attributes which include text and all attributes you want to use in the search e.g. for suggest or search catalog. Last column activates the attribute for sorting in the module
![install wizard, field settings](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/develop/documentation/images/config-product-import-field-settings.png)
  
  
#### Step 6 of installation wizard
In field role configuration you have to assign the attributes of your products to target column in FACT-Finder.

Assign the "id" to data record id for unique identification of the page. Best practice is to use your sku for Display, tracking and campaigns if it is unique to one product.
![install wizard, field roles](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/develop/documentation/images/config-product-import-field-roles.png)
This is the basic setup to run the product page import into the FACT-Finder database.

"Field summary" of "Basic settings" in FACT-Finder backend: 
![field summary, basic settings](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/develop/documentation/images/config-product-import-field-settings-summary.png)


***
   
   
## Importing CMS pages
### Configure fields in FACT-Finder installation wizard
  
#### Step 5 of installation wizard
At page 5 of installation wizard you are asked to configure the cms page attributes. Its similar to the assignment of product attributes (see above)
![install wizard, field settings](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/develop/documentation/images/config-cms-import-field-settings.png)
  
  
#### Step 6 of installation wizard
In field role configuration you have to assign the attributes of a cms page to target column in FACT-Finder. The installation wizard does not care about difference between cms pages and products. A cms page is treated like a kind of product in a separately configured channel.

Assign the page_id to data record id for unique identification of the page. Assign the page title to "Product name".
![install wizard, field roles](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/develop/documentation/images/config-cms-import-field-roles.png)
This is the basic setup to run the cms page import into the FACT-Finder database.
"Product number for display" could be the page_id or the page title. Best practice is to assign the page_id to "Product number for tracking" and "Product number for campaign".