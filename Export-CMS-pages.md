### Configuration Details

To include cms pages into the search you need a secondary channel. Configuration is below the [access configuration](https://github.com/Flagbit/Magento-FACTFinder/wiki/Configuration#access-configuration)<br/>
![image:accessing magento fact-finder cms configuration](https://github.com/Flagbit/Magento-FACTFinder/blob/develop/documentation/images/config-cms-data.png)
<br/>
<br/>
<br/>


### Enable export of cms page
The activation switch for the cms pages is located at the bottom of the modules "Export Configuration" <br/>
![image:enable magento fact-finder cms export](https://github.com/Flagbit/Magento-FACTFinder/blob/develop/documentation/images/config-cms-export.png)
<br/>
<br/>
<br/>


### Configure cms page

cms pages are included in export by default. If you don't want to export several pages choose the "Skip page in export" option at the cms edit page<br/>
![image:accessing magento fact-finder cms configuration](https://github.com/Flagbit/Magento-FACTFinder/blob/develop/documentation/images/config-cms-page.png)<br/>

Export files will include enabled cms pages only

   
   
***
   
   
## Importing CMS pages
### Configure fields in FACT-Finder installation wizard
  
#### Step 5 of installation wizard
At page 5 of installation wizard you are asked to configure the cms page attributes. Activate all attributes which should be imported to FACT-Finders database. In searchable column you should activate all cms page attributes which include text and all attributes you want to use in the search e.g. for suggest or search catalog. Last column activates the attribute for sorting in the module
![install wizard, field settings](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/develop/documentation/images/config-cms-import-field-settings.png)
  
  
#### Step 6 of installation wizard
In field role configuration you have to assign the attributes of a cms page to target column in FACT-Finder. The installation wizard does not care about difference between cms pages and products. A cms page is treated like a kind of product in a separately configured channel.

Assign the page_id to data record id for unique identification of the page. Assign the page title to "Product name".
![install wizard, field roles](https://raw.githubusercontent.com/Flagbit/Magento-FACTFinder/develop/documentation/images/config-cms-import-field-roles.png)
This is the basic setup to run the cms page import into the FACT-Finder database.
"Product number for display" could be the page_id or the page title. Best practice is to assign the page_id to "Product number for tracking" and "Product Number for campaign".