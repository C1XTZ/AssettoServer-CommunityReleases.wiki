Read [this CSP wiki page](https://github.com/ac-custom-shaders-patch/acc-extension-config/wiki/Misc-%E2%80%93-Server-extra-options#freeroam-features) carefully. Everything you want to add goes into the `csp_extra_options.ini`   
**If the file doesn't exist yet, create it yourself. For example:**  
![](https://i.imgur.com/oxp4a21.png)    
Place the file in the `/cfg` folder of your server. If you're running your server via Content Manager, click the `Folder` button and place it there instead.   

For teleporting, two other things have to be done:
* Requiring a minimum CSP version
* Allowing cars in the entry list to teleport

Depending on if you have the full version of Content Manager or not, there are two different ways to accomplish this:

### Via Content Manager (Full Version needed)
In the `Main` tab of your server check `Require CSP to Join`:  
![](https://i.imgur.com/HxAVvsd.png) 

Check `Allow teleporting` for each car on your entry list:  
![](https://i.imgur.com/Il4RrjG.png)

### The manual way
* In `content/tracks` of your server, create a new folder called `csp`
* Move your track folder into `content/tracks/csp`
* In `server_cfg.ini` change the path of your track like this: `TRACK=csp/<CSPversionID>/../<trackname>`, for example `TRACK=csp/1937/../shuto_revival_project_beta`
* In `data/surfaces.ini` of your track, change `SURFACE_0` to `CSPFACE_0`
* In your `entry_list.ini` add a option to the end of each skin, for example `SKIN=<skinname>/ADAn`

|Option||
|---|---|
|`/ABAH`|Allow Color Changing|
|`/ACA3`|Allow Teleporting|
|`/ADAn`|Allow both Color Changing & Teleporting|
|`/AAgf`|Force Headlights|
|`/ABgP`|Force Headlights + allow Color Changeing|
|`/ACg/`|Force Headlights + allow Teleporting|
|`/ADgv`|Force Headlights + allow both Color Changing & Teleporting|

## Making you own Teleport Locations
If you want make Teleport Locations yourself, either use Objects Inspector or [this app](https://gist.github.com/compujuckel/55f2b0ebb0593f62dca35d3b12075edc).  
Create the folder `apps/python/Tpfinder` in your AC installation and put `Tpfinder.py` in there, enable the app in CM and then open it ingame.  
Points will be saved to the python log, e.g. `C:\Users\<Your Username>\Documents\Assetto Corsa\logs\py_log.txt` - headings might be broken until the app gets rewritten.   
**Having this app is NOT necessary to enable teleportation, it's only used to create your own TP locations.**
