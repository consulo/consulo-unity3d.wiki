If you are experiences problems with the Unity3d plugin, here are a few troubleshooting steps that may help:

###Increase memory allocation

From the [Consulo FAQ](https://github.com/consulo/consulo/wiki/Frequently-Asked-Questions):

By default memory available to Consulo is limited at 512 Mb on x32 bit OS or 750 Mb on x64 bit OS. Often when working on a project which is large or has many dependencies Consulo requires more available memory for higher performance.

To see current memory usage enable `Show memory indicator` in `File` > `Settings(Preferences)` > `Appearance` > `Show memory indicator` 

![](http://klikr.org/843f0cef2655e139393575af032c.png)

You can extend the limit by editing file `consulo[x64].vmoptions`(or `idea.vmoptions` on OS X). This is located in the in Consulo `bin` directory (`Applications/Consulo.app/Contents/bin` for OS X).
 
Find the line starting with `-Xmx`:

```
-Xmx750m
```
replace it with the following:

```
-Xmx1024m
```
This will raise available memory limit to 1024 Mb.

###Synchronize project

When a project is changed through an external tool, sometimes it may fall out of sync. Re-synchronize it by right-clicking on the Consulo root project, and selecting "Sync Project" near the bottom of the list. This process may take some time on larger projects.
