Emoji and other symbol characters are part of a standard called Unicode. There are many different formats for storing characters as data in computers - these are called character encoding formats.

Eclipse uses the UTF-8 character encoding format. However, on Windows devices, the Java Virtual Machine uses the Windows-1252 encoding format by default, which does not support Unicode characters. This means you can write emojis in your code fine, but when printed to the output window they won't show up correctly. To fix this, you'll need to configure the JVM to use UTF-8.

With Eclipse open, go to `Run > Run Configurations...`


![](https://github.com/iimurpyh/oodguides/blob/main/charencode-guide-1.png)


In the window that appears, go to the Arguments tab.
In the textbox titled **VM Arguments**, enter the following:
```
-Dstdout.encoding=UTF-8
```


![](https://github.com/iimurpyh/oodguides/blob/main/charencode-guide-2.PNG)

Then go to the Common tab. Confirm that Encoding is set to UTF-8. If it is not, select `Other` and enter UTF-8 as the encoding method to use.

![](https://github.com/iimurpyh/oodguides/blob/main/charencode-guide-3.PNG)

**Hit Apply to save your changes** and then close this window. You should now be able to use Unicode characters in Eclipse's console output.

You will have to repeat this process for each Java application you make in Eclipse.