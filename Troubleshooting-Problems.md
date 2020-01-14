<!-- Troubleshooting Problems -->

## System.FormatException / Input string was not in a correct format

Sometimes when running MAGIC or calibrateR2, you may encounter a crash. If you look at the details, you will see something about having a format exception or that the string was not in a correct format at System.Number.StringToNumber or something similar.

This might be related to your Windows Region and Language options (accessible from Control Panel). The decimal symbol on non-English versions of Windows may not be set to '.' (period), but ',' (comma) or some other character. If this is the case, then the above error can happen. A workaround is to set the decimal symbol to '.' temporarily and then run MAGIC. This should fix the problem. When finished, be sure to change it back so as to not break other programs.

The dialog to change the decimal symbol is accessed via** Region and Language** options in Control Panel. It is under **Formats**. There should be a button called **Customize** or **Additional Settings**. From there you can change the decimal symbol.

We will try to fix this in a future version of MAGIC.