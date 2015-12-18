Once you have the project open in IntelliJ you have to do a couple of things.

[Configure SDK](https://github.com/millennialmedia/intellibot/wiki/Development-Setup#configure-sdk) |
[Add Python](https://github.com/millennialmedia/intellibot/wiki/Development-Setup#add-python) |
[Debug Plugin](https://github.com/millennialmedia/intellibot/wiki/Development-Setup#debug-plugin)

### Configure SDK

Under `Project Structure>SDKs` you have to setup an SDK.  This should be pointed to your IntelliJ home directory not a traditional java SDK.  you want to have JDK 6 for it to use in the background. JDK 7 does not seem to work well.  If you actually need to debug IntelliJ classes then you have to download the sources out of [github](https://github.com/JetBrains/intellij-community).  I find that to be unnecessary at this time anyways.

![Setting up the intellij sdk](https://raw.githubusercontent.com/millennialmedia/intellibot/master/wiki/dev_setup/intellij_sdk.png)

### Add Python

I have the python plugin installed to IntelliJ.  I then add this as a library to Project `Structure>Libraries`.  You can either download it form the JetBrains [repository](http://plugins.jetbrains.com/plugin/631?pr=github) or find it in your IntelliJ work directory.  Its sources are also in [githib](https://github.com/JetBrains/intellij-community/tree/master/python).  If you plan to build the plugin, make sure that the python library is marked as 'scope = provided' otherwise it will generate a .zip as opposed to a .jar and give you some headache.

![Adding the python library](https://raw.githubusercontent.com/millennialmedia/intellibot/master/wiki/dev_setup/python_library.png)

### Debug Plugin

If you want to debug the plugin then you have to setup a plugin config.  This is rather straight forward.  Once you have this you can run a separate version of IntelliJ and it will automatically have the latest plugin version.  It responds to break points in the plugin code just fine.

![Creating the IntelliJ run configuration](https://raw.githubusercontent.com/millennialmedia/intellibot/master/wiki/dev_setup/plugin_config.png)