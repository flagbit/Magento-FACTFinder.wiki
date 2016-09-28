<s>For starters, the module comes with an alternative template, that looks very similar but uses the built-in [script.aculo.us slider](http://madrobby.github.com/scriptaculous/slider/) functionality.</s> Unfortunately, as it stands you cannot switch this template through the layout XML, because it is inserted dynamically. You can find the code that determines the template in the file `app/code/community/FACTFinder/ASN/Block/Layer.php` within the function `initializeAfterSearchNavigation`. Change this line to the desired template file:

```php
$filterBlock->setTemplate('factfinder/asn/layer/filter/slider.phtml');
```

In addition you can always create your own template, using the two existing ones as example code. When doing so, pay attention to where the PHP variables are inserted.