The most important thing that you can help us to help you is the log file.

You can find out the location of the log
````
menu Help -> About
````
Scroll down and look for the line
````
Log file: /some/path/to/logFile/hleOfxQuotes-log.txt
````
If problem is repeatable
* Clear the log (rename it) so that we will have a clean log file
* Go through the step to duplicate the problem. Quit tool.
* Provide the log file

If the problem is not repeatable
* Just send the log file as-is

Useful log entries in the log file (starting with Build_20180802_219)

### Version, OS, Java 
These will get log on startup showing the directory, OS version and Java version.
````
0 [main] INFO  com.hungle.msmoney.gui.GUI.main(GUI.java:2539) - Version: hleOfxQuotes-gui-Build_20180802_219
3 [main] INFO  com.hungle.msmoney.gui.GUI.main(GUI.java:2542) - Current directory is /path/to/directory/hleOfxQuotes/.
4 [main] INFO  com.hungle.msmoney.core.log4j.Log4jUtils.logLog4jInfo(Log4jUtils.java:17) - Log file: hleOfxQuotes-log.txt
5 [main] INFO  com.hungle.msmoney.core.jvm.JvmInfo.logJvmInfo(JvmInfo.java:26) - java.home: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.181-3.b13.el7_5.x86_64/jre
5 [main] INFO  com.hungle.msmoney.core.jvm.JvmInfo.logJvmInfo(JvmInfo.java:27) - java.runtime.name: OpenJDK Runtime Environment
5 [main] INFO  com.hungle.msmoney.core.jvm.JvmInfo.logJvmInfo(JvmInfo.java:28) - java.runtime.version: 1.8.0_181-b13
6 [main] INFO  com.hungle.msmoney.core.jvm.JvmInfo.logJvmInfo(JvmInfo.java:29) - os.name: Linux
6 [main] INFO  com.hungle.msmoney.core.jvm.JvmInfo.logJvmInfo(JvmInfo.java:30) - os.arch: amd64
6 [main] INFO  com.hungle.msmoney.core.jvm.JvmInfo.logJvmInfo(JvmInfo.java:31) - os.version: 3.10.0-693.21.1.el7.x86_64
````

### Update prices
When you click on 'Update Prices'
````
11118 [pool-1-thread-1] INFO  com.hungle.msmoney.qs.net.AbstractHttpQuoteGetter.logQuoteRequestSummary(AbstractHttpQuoteGetter.java:351) - SUMMARY: requests=2, responses=2
11119 [pool-1-thread-1] INFO  com.hungle.msmoney.qs.net.AbstractHttpQuoteGetter.getQuotes(AbstractHttpQuoteGetter.java:342) - < END getQuotes, delta=1134 ms
````
shows how many quotes were requested and number of responses and how long did it takes.

### Save to CSV file
When you choose to save to a CSV file
````
120980 [AWT-EventQueue-0] INFO  com.hungle.msmoney.gui.md.MdUtils.toMdCsvBeans(MdUtils.java:187) - Adding mdCsvBean=MdCsvBean [price=13.0900 USD, symbol=MPO, date=Thu Aug 02 12:15:00 PDT 2018]
120981 [AWT-EventQueue-0] INFO  com.hungle.msmoney.gui.md.MdUtils.toMdCsvBeans(MdUtils.java:187) - Adding mdCsvBean=MdCsvBean [price=0.7680 GBP, symbol=USDGBP=X, date=Thu Aug 02 12:18:00 PDT 2018]
120981 [AWT-EventQueue-0] INFO  com.hungle.msmoney.gui.md.MdUtils.toMdCsvBeans(MdUtils.java:199) - Adding mdCsvBeanAsDerivedValue=MdCsvBean [price=1.30208333 GBP, symbol=GBPUSD=X, date=null]
121165 [AWT-EventQueue-0] INFO  com.hungle.msmoney.gui.md.MdUtils.saveToCsvUsingVelocity(MdUtils.java:62) - templateDecimalSeparator=Default (Use system Locale)
121165 [AWT-EventQueue-0] INFO  com.hungle.msmoney.gui.md.MdUtils.saveToCsvUsingVelocity(MdUtils.java:81) - language=
121166 [AWT-EventQueue-0] INFO  com.hungle.msmoney.gui.md.MdUtils.saveToCsvUsingVelocity(MdUtils.java:83) - country=
121254 [AWT-EventQueue-0] INFO  com.hungle.msmoney.core.qif.VelocityUtils.mergeTemplate(VelocityUtils.java:68) - mergeTemplate, toFile=/tmp/mdQuotes-ft.csv
````
shows the symbols and prices that will be written to the file and file name.


