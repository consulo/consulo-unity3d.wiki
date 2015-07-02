If you are experiences problems with the Unity3d plugin, here are a few troubleshooting steps that may help:

###Increase memory allocation

By default memory available to Consulo is limited at 512 Mb on x32 bit OS or 750 Mb on x64 bit OS. Often when working on a project which is large or has many dependencies Consulo requires more available memory for higher performance. Please see the [Consulo FAQ](https://github.com/consulo/consulo/wiki/Frequently-Asked-Questions) for instructions on how to increase allocation.

###Synchronize project

When a project is changed through an external tool, sometimes it may fall out of sync. Re-synchronize it by right-clicking on the Consulo root project, and selecting "Sync Project" near the bottom of the list. This process may take some time on larger projects.
