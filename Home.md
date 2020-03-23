  # Welcome to the Debug Visual Studio plugin homepage!

Debug Visual Studio plugin was developed by Luiz Motta.  

That tool is designed to help developers use the [Visual Studio Code](https://code.visualstudio.com/) debuger inside the a plugin in QGIS.

**For use need install the ptvsd's module.**
```shell
pip3 install ptvsd
```

**Steps for use the plugin.** 
* Run the plugin
*See Port and Host in message*

![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/plugin_01_run.png)
![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/plugin_02_message.png)

* In VS Code Debbuger *create a launch.json file*

![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/vscode_01_create_lauch-json.png)

![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/vscode_02_node_lauch-json.png)

* Edit launch.json file

![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/vscode_03_qgis_lauch-json.png)

* Create a breakpoint in script

![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/vscode_04_breakpoint.png)

* Run debugger tool

![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/vscode_05_start_debug.png)
![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/vscode_06_tools_debug.png)

* Debugger in action

![alt-text-1](https://github.com/lmotta/debug_vs_plugin/blob/master/doc/vscode_07_action_debug.png)
