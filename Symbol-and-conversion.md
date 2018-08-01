After you specify as symbol such as IBM and click on 'Update prices', here is what happens under the hood

We will ask for the quote server for current quote info for IBM. At this point, the quote server can say 'Yes, I have the data' or 'No, I don't have the data'

If 'No, I don't have the data', the symbol will end up in the 'Not found prices' tab. See also [Common problems](https://github.com/hleofxquotes/hleofxquotes/wiki/Symbol-and-conversion#common-problems)

If 'Yes, I have the data', we will check to see
   * If we need to convert the quote price to your base currency. In this context, your 'base currency' is the value of the 'Default currency' in the tool. SO (THIS IS VERY IMPORTANT), make sure that you have set the value of 'Default currency' in hleofxquotes to match your base currency.
   * If we need to convert to your base currency, do we have the the exchange rate? You can help out by specifying the exchange rate symbol in the list of symbols. For example, your base rate is GBP and Yahoo has IBM quote in USD, you want to do something like this
````
IBM
USDGBP
````

If we need to convert and there is no exchange rate available, we will default 1 which in all likely hood is NOT what you want.

Next, we need to figure out if the symbol used to send to the quote server (hence quoteSourceSymbol) is the same as that of you application.

If same, we are good.

If not the same, we need to remember that so that when we export the data we will use your application symbol instead of the quoteSourceSymbol. 

### Use case
1. You have MPO (Midstates Petroleum Company Inc) in your application
1. For FT quote source, you need to use MPO:NYQ to get the right price
1. You will need to specify MPO/MPO:NYQ. This reads symbol -> quoteSourceSymbol
1. You are almost there, the one thing missing is that there is NO exchange rate. No problem, just add `USDGBP'
1. Compare the value between tab 'Quote Source Prices' and 'Converted Prices' to see the affect of symbol vs quoteSourceSymbol and quoteSoureCurrency vs baseCurrency

### Symbol syntax
The full symbol syntax is symbol/quoteSourceSymbol/quoteSourceCurrency/baseCurrency

* MPO 
   * symbol: MPO
   * quoteSourceSymbol: MPO
   * quoteSourceCurrency: what provided by quoteSource
   * baseCurrency: tool's 'Default currency'
* MPO/MPO:NYQ
   * symbol: MPO
   * quoteSourceSymbol: MPO:NYQ
   * quoteSourceCurrency: what provided by quoteSource
   * baseCurrency: tool's 'Default currency'
* MPO/MPO:NYQ/USD/GBP
   * symbol: MPO
   * quoteSourceSymbol: MPO:NYQ
   * quoteSourceCurrency: USD
   * baseCurrency: GBP

### Common problems
* No result. Check the 'Not Found Prices' tab. If your quote ends there, use quote source web site to check for valid symbol
   * Yahoo: https://finance.yahoo.com/
   * FT: https://markets.ft.com/data/search?query=&country=&assetClass=
* Got result but price in my app does not update. Check to see if the symbol in 'Converted Prices' match the symbol you have in your app
* Got result but price imported is wrong. Check price in 'Converted Prices' to make sure that it has the right currency. If not check to see if the tool 'Default currency' matched your base currency.
* Got result but price imported is wrong part #2. Check price in 'Converted Prices' to make sure that it has the right value. Is there a exchange rate available? if no exchange rate available, make sure to to add a currency symbol such as 'USDGBP'
 
### Default value
* If you don't specify the base currency for the symbol, we will use the tool's 'Default currency'
* If we need to convert currency and there is no exchange rate, we will use exchange rate of 1

