### How can I verify if my FACT-Finder settings are working?

A first verification is already carried out during configuration. Once you enable the FACT-Finder search in the configuration and save the settings, the module will carry out a test search in the background. If this test search could not be carried out successfully, then a message is displayed; in most cases, the reason for this problem is an incorrect setting. You can also use this mechanism later to verify whether everything is fine just by sending the configuration again.

### The configuration shows that everything is fine. But the frontend is showing Magento’s standard search. What is wrong now?
The FACT-Finder module has been adapted closely to the Magento standard. For this purpose, some functions have intentionally been changed, but in most cases we have used Magento’s standard HTML templates. This should normally enable FACT-Finder to replace and improve the search results immediately after installation.
If FACT-Finder’s output is not displayed, this may have several causes, most of which are connected with customisation in the particular Magento entity. The two most probable possibilities are:
* Other modules have been installed in Magento, changing the same functions, but which are favored during processing. These other modules must either be deactivated or a developer must make adjustments.
* The layout and/or the templates have been changed in Magento, so that FACT-Finder’s logic is no longer selected. The templates must either be adjusted, or the templates/layouts must be reset to the system standard. You can test this case by deactivating the shop-specific themes in the tab General -> Design in the system configuration and carrying out a new test.

### How do I have to set the Cron-Job in order to activate order tracking?
Cron-Jobs help you complete recurring tasks. Magento offers the possibility to do several jobs via one central Cron-Job. You must have your (Linux) operating system regularly process the file cron.php with PHP. You can assure this by executing the following command in the command line:
<pre>
crontab -e -u www-data
</pre>
Crontab opens an editor helping you adjust the Cron-Job definitions in the Cron-Job index. The parameter -e opens edit mode, helping you to see and change existing jobs as well as add new ones. The second parameter -u www-data opens the jobs of the user www-data. For www-data, you should enter the user of your web server, so that the jobs can be executed with the respective rights later.

In the editor which is then displayed, please enter the following line:
<pre>
* * * * * /usr/bin/php /var/www/cron.php
</pre>
This command will open the above mentioned cron.php every minute<sup>*1</sup> and therefore also start and execute the FACT-Finder job. Please keep in mind to adjust the path leading to php (in this example: /usr/bin/php) and Magento (in this example: /var/www) to fit your system, if needed.
Once you save this setting and close the editor, the Cron-Job should automatically be installed and activated. In order to verify whether everything is working, you can either check this in your Cron-Log, when activated, or search for current entries in the index cron_schedule of your Magento data base by using phpMyAdmin – if those entries exist, the job will be started correctly.

\*1 _The five stars symbolize a timed schedule which helps you define minutes, hours, days, months, and weekdays for execution. In this case, the job will be carried out at those optionally defined values, i.e. every minute. It is generally recommended to retain these settings._

### Error "String could not be parsed as XML"

This error ocures if curl does not deliver a proper XML result. This can happen if FACT-Finder is not reachable or does not respond until the time out.
In such case it's important to check the performance critical components at the shop before contacting the FACT-Finder support:
* how many products can/should be delivered with one request?
* are there network problems between the servers (shop & FACT-Finder)?
* is the shop to loaded to fetch the results fast enough?

After checking those settings, please report the results to the FACT-Finder support and let them check about the performance of FACT-Finder itself.

### Allowed Memory Size Exhausted during product export
See http://stackoverflow.com/questions/18440379/magento-1-7-allowed-memory-size-exhausted-simplexml

Our two cents:
Yes, we agree - doing an export on the fly from the database is not so optimal and we want to change that to have it done during a cronjob triggered process where the memory limits can be set differently without influencing the Magento system: #35 

### Click tracking is not working(#faq-click-tracking)
Please have a look into [[Tracking]].
The module tracks all clicks within magento standard container having the css class "col-main". If your templates overwrite magento or factfinder modules default templates, you have to 
* add this class to your search catalog HTML container or you have to 
* overwrite the [click.phtml](https://github.com/Flagbit/Magento-FACTFinder/blob/73061d7e6dbb1935b9e288bda513b125c042dd87/src/app/design/frontend/base/default/template/factfinder/tracking/click.phtml#L16) template to listen on your search catalog container. Change the first parameter of `new FactfinderTracking()` to your search catalog containers class or id ".your-class" or "#your-id"