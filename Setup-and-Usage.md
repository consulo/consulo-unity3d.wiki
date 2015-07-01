###Plugin Installation
- Launch Consulo
- File Menu -> Settings
- Under "IDE Settings", select Plugins
- Look for 'Unity3D', and ensure it is selected.

If 'Unity3D' does not exist, do the following:
  - Click "Browse Repositories" at the bottom of the window
  - Search for and install ALL of the following repositories
  - (A blue title indicates it's already installed)
   - Unity3D
   - C#
   - .NET Core
   - Spellchecker
   - XML
   - IntelliLang
   - Regexp
   - JavaScript Support

- Once everything has been installed, close the settings window and restart Consulo.

### Locating the Unity SDK
Note: If Unity3D is installed to its default location, Consulo will locate it automatically and this step may be skipped.
 - Create a new empty project
 - File Menu -> Project Structure
 - Under 'Bundles', locate 'Unity3D'
 - Right-click 'Unity3D', select 'Add New SDK' -> 'Unity3D'
 - In the dialogue box that opens, select your Unity install directory and press Ok

### Manually Importing a Unity Project

 - From the File Menu, select 'Import Project"
 - Select the root directory of your Unity Project, press OK
 - You'll be prompted to 'Import project from external model' - choose Unity3D, then OK.
 - On the next window, ensure the correct Unity SDK is selected, and press Finish.
 - The project is now opened in Consulo

### Configuring Consulo as the external script editor for Unity

- Launch Unity Editor
- From the Edit Menu, select 'Preferences'
- Select the 'External Tools' tab
- Click on the the 'External Editor' dropdown box, and select "Browse"
- Locate your Consulo installation directory, and select the executable file.
 - For example: ../Consulo/bin/consulo64.exe
- Once complete, the dropdown box should say "Consulo Windows Launcher"
- Select the "Editor Attaching" checkbox
- Close the preferences window
- Now whenever you double-click a script from within Unity (or right-click and select 'Edit Script', Consulo will be launched and the specific script file will be opened.

### Running the game from Consulo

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

### Debugging with Consulo
 - From within the Unity Editor, select a script in your project and edit it using Consulo (see earlier instructions on how to link Consulo as a Script Editor for Unity)
 - Now change around some code, and add a breakpoint somewhere you can control.
 - Once done, save the code from within Consulo.
 - Back in the Unity Editor, run the scene.
 - Cause the breakpoint to trigger, and you'll notice that execution pauses at the breakpoint, with the full call stack available to Consulo. 

### Standalone debugging with Consulo
 - From within the Unity Editor, go to the File menu and select 'Build Settings'
 - Select your platform, and then enable both 'Script Debugging' and 'Development Build'
 - Select 'Build' and choose the destination to save the .exe
 - Now launch the .exe by double-clicking on it.
 - If a 'launcher' window comes up allowing you to change resolution, etc, continue past this so that the game itself actually launches.
 - Now switch to Consulo, and click the 'Attach to Process' button (top-right of screen): ![](http://snag.gy/une0O.jpg)
- Select the appropriate process, i.e. 'WindowsPlayer-<your computer name>', and press OK.
- You are now debugging the standalone program from within Consulo.
  - Note: To use breakpoints, you must have them saved to the file BEFORE building the project from within Unity. Any code changes will require a manual rebuild from within the Unity Editor (with 'Script Debugging' enabled), as debugging on a standalone build cannot currently be enabled from within the Unity batch loader Consulo uses.