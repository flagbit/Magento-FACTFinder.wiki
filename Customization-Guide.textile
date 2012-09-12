h2. How can I modify how the Suggest results are displayed?

As of version 4.0, all modification can be done from within the template files. We recommend that you create your own template as a copy of the existing template file `form.advancedsuggest.phtml` (to be found in `app\design\frontend\base\default\template\factfinder\`) and then use the new template in `app\design\frontend\base\default\layout\factfinder.xml`).

The template file contains a rather long JavaScript method called `loadDataCallback`. The function is responsible for constructing the whole Suggest result from the JSON response delivered by the module. The downside is that you have to generate the Suggest result in code instead of just defining a few HTML templates. The upside, however, is that you can create pretty much anything within this function. The original `form.advancedsuggest.phtml` showcases the following capabilities:

* Using results from all FACT-Finder channels (primary and all secondary channels)
* Grouping by channel and inserting of headlines without compromising script.aculo.us's keyboard control
* Highlighting of different Suggest result types
* Inclusion of Suggest image thumbnails if available
* Display of hit counts if available
* Internationalization

A whole lot more can be thought of:

* Grouping by result types
* Display of any custom FACT-Finder Suggest attribute
* Abandoning the fixed list structure with `<ol>` and `<li>` and introducing `<div>`s (or any other HTML structure)
* ...and so on

However, there are a few things you need to pay attention to, when creating your own `loadDataCallback` for everything to go smoothly.