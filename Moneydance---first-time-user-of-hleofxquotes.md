(DRAFT - not ready for general distribution)

Some tips for Moneydance user who is using hleofxquotes tool for the first-time:

* Make sure you have the latest version of hleofxquotes and Mike Bray's extension
   * hleofxquotes: check [this link](https://github.com/hleofxquotes/hleofxquotes/tree/master/dist)
   * Mike's extension: check [this link](https://bitbucket.org/mikerb/moneydance-2015/wiki/Extensions)
* Start small. Try one symbol first. Here are some suggestions on things that you can try
   * Enter just IBM in the Yahoo tab. Then click on 'Update prices'. Are you getting a value for the price?
   * Now try IBMXYZ using Yahoo. Are you getting value for the price? Hints: take a look at the "Not Found Prices" tab
   * Now try IBM2/IBM. What is the difference between the value between tab 'Quote Source Prices' and 'Converted Prices'. Hints: Note value in column 'Symbol' between the two tabs. Ask yourself, when would you use just IBM vs IBM2/IBM?
   * Now try IBM2/IBM/USD/GBP. Hints: Note the difference in column 'Symbol' and column 'Price' between the two tabs: 'Quote Source Prices' and 'Converted Prices'. Another hint: we are using the exchange rate of 1.00.
   * Now try
````
IBM2/IBM/USD/GBP
USDGBP=X
````
What change? Hints: we are using the exchange rate value of USDGBP=X
