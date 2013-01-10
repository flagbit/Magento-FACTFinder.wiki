## Common information

In general FACT-Finder can run with any other data export as well, if it fits the FACT-Finder requirements and exports the SKU or the entity IDs.
However the module also has the ability to create a data export. That export can be downloaded via an URL which can be found inside the FACT-Finder section of the Magento configuration - it's different for each store. The URL is build like that:  
`{shop-domain}/factfinder/export/product?key={password-md5-hash}[&store={storeid}]`

The placeholders have these meanings:

- {shop-domain}: the address where the Magento start page is reachable - depending on the setup it can be a path and eventually must end with "index.php" (if no rewriting is enabled). Example: `http://foo.com/bar/index.php`
- {password-md5-hash}: to restrict the download, the password md5 hash of the configured FACT-Finder authentication user must be specified at the "key" parameter. This is also the password which is used from the module to authenticate against the FACT-Finder service. 
- {storeid}: if a export should be done for a store which is not the default store, the store id has to be specified. (The store id is not the store code). If the store is part of the shop-domain (so each store has it's own domain), this is not necessary as well.

It might be important to know, that the export is generated with each request. So there is no static file which is just downloaded but each time the database is requested for the current values. This means that the export can stress the server for the time of the export.


## Which values are exported?

These five fields are exported all the time:
- `id` (it's the entity id of the database product-records)
- `sku`
- `parent_id` (depending on which identifier (id or sku) is configured for the module, this is the identifier of the parent product (for example that's a configurable product for a simple product). If no parent product exists, the parent_id is the id of the product itself.)
- `category` (the category path of the product in the format FACT-Finder expects it)
- `filterable_attributes` (a collection with all attributes that are defined as "filterable". The attributes are formatted in a certain key-value format as FACT-Finder expects it)
- `searchable_attributes` (a collection with all attribute values that are defined as "searchable". The values are simply separated by space)

Additionally all system attributes are exported as a separate csv field. Normally this are attributes like "name", "price", "description" etc.
Also all attributes are added as a separate field, which are defined as "sortable".

Last but no least there is a possibility to explicitly add attributes to the export. In that case they won't be inside the "filterable" or "searchable" attributes field.
You can do that inside the store-specific configuration.