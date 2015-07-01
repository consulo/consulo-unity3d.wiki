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
   - Microsoft .NET
   - Mono .NET
   - Spellchecker
   - XML
   - IntelliLang
   - Regexp
   - JavaScript Support

- Once everything has been installed, close the settings window and restart Consulo.

### Locating the Unity SDK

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
- Select the "Run Configuration" drop-down in the top-right part of Consulo (see picture)
![](http://pasteboard.co/1COTapzs.png)
