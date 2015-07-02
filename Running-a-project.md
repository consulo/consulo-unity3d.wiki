### Running a Unity Project from Consulo

Note: This feature may be removed in upcoming versions of the plugin.

- Launch Unity Editor
- Launch Consulo
- Select the "Run Configuration" drop-down in the top-right part of Consulo:
![](http://snag.gy/YT05K.jpg)
- Select "Edit Configurations"
- Click the Green Plus icon at the top-left of the window that appears
- Choose 'Unity Application", then press OK to close the window.
- Next, select the "Attach to Process" button in the top-right: ![](http://snag.gy/une0O.jpg)
- Select 'Unity.exe' and press Ok.
- Now you can run the application from within Consulo using the green triangle button: ![](http://snag.gy/omasK.jpg)
  
 >Note, if you get a compilation error, the logfile (located under C:\Users\name>\AppData\Local\Unity\Editor\Editor.log) may indicate the following: "Aborting batchmode due to failure: Fatal error! It looks like another Unity instance is running  with this project open." This is currently a bug. You will have to close Unity Editor in to launch the game from Consulo.