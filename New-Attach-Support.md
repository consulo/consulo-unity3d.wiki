This wiki is for Consulo users with Unity plugin #1688 or higher

## Note

Previous attach mode was dropped

## Reasons

 * Strange action "Unity attach" almost without settings. Settings "Attach to first process" not working if more than one process running on host (like UnityEditor, and some debug process)
 * Wanna unify Unity Attach
 * Add settings for Unity Attach. In new unity attach - you can specify what you want. Attach to **Unity Editor**, or to specified **process with name**, or **select process from dialog** 


## Reimport project

First of all, you need Reimport project via action "Re-import Unity Project"

![](http://klikr.org/cd0b01d6586d3886d16fb9b86518.png)

## After import

After import you will see, new Run Configuration "Attach to Unity Editor". For debugging - you need click Debug (green bug without unity icon)

![](http://klikr.org/10ec02d43ed82f822d0d1d8099a1.png)

You can edit this Run Configuration 

![](http://klikr.org/6c3d44d1f30767de86abff9372b1.png)

And see new settings

![](http://klikr.org/2ce79868974be58a7129f993dcbc.png)
 

# PS
Old Unity attach will be dropped after few weeks



