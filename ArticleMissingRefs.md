

# The problem #

When Tagbase first starts up, it hangs on the splash screen and reports an error.

![http://tagbase.googlecode.com/svn/trunk/images/MissingRef1.jpg](http://tagbase.googlecode.com/svn/trunk/images/MissingRef1.jpg)

  * Close the Microsoft Visual Basic window and click `OK` when prompted to stop the debugger
  * Click `Halt` to stop the code
  * Click once again on the splash screen to close it and begin the following fix

This happens when
  1. you are switching from working on a more recent version of MS Office to working in an older version of MS Office or
  1. plugins are not correctly installed.

# Switching from new to old versions of MS Office #

  * Press ALT+F11 to open the Visual Basic Editor. Or navigate from the menu: `Tools` > `Macros` > `Visual Basic Editor`

  * In the new window, `Microsoft Visual Basic - Missing References`, go to `Tool` > `References`

  * You should see something like:

> ` MISSING: Microsoft Excel Object Library 10.0 `

![http://tagbase.googlecode.com/svn/trunk/images/MissingRef2.jpg](http://tagbase.googlecode.com/svn/trunk/images/MissingRef2.jpg)


  * Uncheck the missing reference, and replace with (tick) the correct reference from the list (scroll).

![http://tagbase.googlecode.com/svn/trunk/images/MissingRef3.jpg](http://tagbase.googlecode.com/svn/trunk/images/MissingRef3.jpg)

  * Click `OK` and you are done!

If you can't find a replacement, it is likely you don't have the plugins installed correctly. A video for updating the references can be seen [here](http://accessblog.net/2006/05/how-to-deal-with-missing-references.html) by Alex Dybenko.

# Plugins #

  * Press ALT+F11 to open the Visual Basic Editor. Or navigate from the menu: `Tools` > `Macros` > `Visual Basic Editor`

  * In the new window, `Microsoft Visual Basic - Missing References`, go to `Tool` > `References`

  * You should see something like:

> ` MISSING: MapWinGis Components `

![http://tagbase.googlecode.com/svn/trunk/images/MissingRef4.jpg](http://tagbase.googlecode.com/svn/trunk/images/MissingRef4.jpg)

Refer to [Plugins Installation](HowToInstallPlugins.md) to install all required plugins.