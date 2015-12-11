In the case of pycharm this should work without issue.  In the case of IntelliJ you will need the [Python plugin](http://plugins.jetbrains.com/plugin/631?pr=) that JetBrains provides and supports.  Under `Preferences>Plugins>Install Jetbrains Plugin...`:

![the python plugin](https://raw.githubusercontent.com/millennialmedia/intellibot/master/wiki/python_interpreter/intellij/python_plugin.png)

From there you will have to configure a python SDK.  Under `Project Structure>SDKs`:

![configuring the SDK](https://raw.githubusercontent.com/millennialmedia/intellibot/master/wiki/python_interpreter/intellij/project_sdk.png)

Lastly you need to associate it as in interpretor for your project.  Under `Project Structor>Project>Project SDK` or `Project Structor>Module>Python Interpretor`:

![configuring the interpretor](https://raw.githubusercontent.com/millennialmedia/intellibot/master/wiki/python_interpreter/intellij/module_interpretor.png)

The easiest way to tell if the plugin is setup correctly is to open a .py file and confirm that it works.  Its imports should be resolved and its function linking and such should be functional.  If this is the case they you should get the same functionality in the Robot files for python.