

## Error "String could not be parsed as XML"

This error ocures if curl does not deliver a proper XML result. This can happen if FACT-Finder is not reachable or does not respond until the time out.
In such case it's important to check the performance critical components at the shop before contacting the FACT-Finder support:
* how many products can/should be delivered with one request?
* are there network problems between the servers (shop & FACT-Finder)?
* is the shop to loaded to fetch the results fast enough?

After checking those settings, please report the results to the FACT-Finder support and let them check about the performance of FACT-Finder itself.

## Allowed Memory Size Exhausted during product export
See http://stackoverflow.com/questions/18440379/magento-1-7-allowed-memory-size-exhausted-simplexml

Our two cents:
Yes, we agree - doing an export on the fly from the database is not so optimal and we want to change that to have it done during a cronjob triggered process where the memory limits can be set differently without influencing the Magento system: #35 