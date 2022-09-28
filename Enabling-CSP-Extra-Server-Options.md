**Read [this CSP wiki page](https://github.com/ac-custom-shaders-patch/acc-extension-config/wiki/Misc-%E2%80%93-Server-extra-options) carefully. Everything you want to add goes into the `csp_extra_options.ini`   
If the file doesn't exist yet, create it yourself. For example:**  
![](https://i.imgur.com/oxp4a21.png)    
Place the file in the `cfg` folder of your server. If you're running your server via Content Manager, click the `Folder` button and place it there instead.   

# Enabling Teleportation
For teleporting, two other things have to be done:
* Requiring a minimum CSP version
* Allowing cars in the entry list to teleport

Depending on if you have the full version of Content Manager or not, there are two different ways to accomplish this:

### With Content Manager (Full Version needed)
In the `Main` tab of your server check `Require CSP to Join` and type the desired CSP version ID or click on `Autofill` to autofill the version you are currently using.  
![](https://i.imgur.com/HxAVvsd.png) 

Check `Allow teleporting` for each car on your entry list.  
![](https://i.imgur.com/Il4RrjG.png)

### Without Content Manager
* In `content/tracks` of your server, create a new folder called `csp`
* Move your track folder into `content/tracks/csp`
* In `server_cfg.ini` change the path of your track like this: `TRACK=csp/<CSPversionID>/../<trackname>`, for example `TRACK=csp/1937/../shuto_revival_project_beta`
* In `data/surfaces.ini` of your track, change `SURFACE_0` to `CSPFACE_0`  
**!! ONLY CHANGE THIS ONE SURFACE, LEAVE THE OTHERS AS THEY ARE !!**
* In your `entry_list.ini` add a option to the end of each skin, for example `SKIN=<skinname>/ADAn`

# Making your own Teleport Locations
You can use the Objects Inspector or the [comfy map app](https://www.racedepartment.com/downloads/comfy-map.52623/) to determine the coordinates and heading.  
The formating is as follows:
```ini
POINT_0 = Name               ; destination name
POINT_0_GROUP = Group Name   ; optional group
POINT_0_POS = X, Y, Z        ; coordinates
POINT_0_HEADING = 0          ; heading angle in degrees
```  
**Having this app is NOT necessary to enable teleportation**

# Enabling Color Changing
To change colors, you have to use **ONLY ONE** of these two options:
```ini
[CUSTOM_COLOR]
ALLOW_IN_PITS = 1
ALLOW_EVERYWHERE = 1
```  
If AI cars are allowed to change their colors everywhere they will spawn with a random color.  
Keep in mind that you still need to check `Allow to change colors in pits` via the entry list even if you're using `ALLOW_EVERYWHERE`.  

# Allowing Wrong Way
All you have to add is:
```ini
[EXTRA_RULES]
ALLOW_WRONG_WAY = 1 
```  
If you get teleported back to pits, you need to remove or rename the `fast_lane.aip` for the track in your own local gamefiles.  
By default: `C:\Program Files (x86)\Steam\steamapps\common\assettocorsa\content\tracks\<trackname>`.  

# Adjusting Pit Speed & Collisions
There are more options available [here](https://github.com/ac-custom-shaders-patch/acc-extension-config/wiki/Misc-%E2%80%93-Server-extra-options#pit-speed-limiter-settings) but in the context of a free roam traffic server only two options make sense to use:
```ini
[PITS_SPEED_LIMITER]
KEEP_COLLISIONS = 0
SPEED_KMH = 80
```  
`KEEP_COLLISIONS` will either activate (`1`) or deactivate (`0`) collisions between cars in the pits. `SPEED_KMH` should be self explanatory, the default is `80`.

# Setting up Install Missing Content 
It's possible to allow people to download missing content like tracks and cars in Content Manager directly.   
![](https://i.imgur.com/HfLjm64.png)  
Keep in mind that you will need to upload these files somewhere as they aren't downloaded via AssettoServer directly.

### With Content Manager
* Navigate to the `Details` Tab in your Server preset.
* In the `Share Mode` tab select "Download URL" and paste the direct download link into the `Download from` field.
* Leave `Version Required` as it is since CM will autofill these for you, then save and start the server.

![](https://i.imgur.com/TN1XGgZ.png)
### Without Content Manager
* Navigate to the `cfg` folder of your server.
* Create a `cm_content` folder and in that folder a file named `content.json`.
* In `content.json` you can now configure download links like so:
```json
{
  "cars": {
    "car_name_here": {
      "url": "download url here",
      "version": "version here"
    },
    "car_name_two": {
      "url": "download url here",
      "version": "version here"
    }
  },
  "track": {
    "url": "download url here",
    "version": "version here"
  }
}
```
* The `version` version has to match the version shown in the `Author` field in the content tab of the car/track.
![](https://i.imgur.com/eKKVEND.png)

# CSP Entry list Codes 
|Code|Option|
|---|---|
|`/ACA3`|Allow Teleporting|
|`/ABAH`|Allow Color Changing|
|`/ADAn`|Allow both Color Changing & Teleporting|
|`/AAgf`|Force Headlights|
|`/ACg/`|Force Headlights + allow Teleporting|
|`/ABgP`|Force Headlights + allow Color Changing|
|`/ADgv`|Force Headlights + allow both Color Changing & Teleporting|  

This is **NOT** a full list of all codes and options available, just a collection of the most useful ones.
These tweaks are stored in skin IDs in `entry_list.ini`. Just use a slash and then base64-encode a structure with first byte for the version, second byte for the actual values and third byte acting like a checksum. [Here is how it’s done by Content Manager](https://github.com/gro-ove/actools/blob/master/AcManager.Tools/Objects/ServerDriverCspOptions.cs#L123).  

# CSP Version IDs
The easiest way to get the ID for the CSP Version you're using is opening Content Manager and navigating to `Settings > Custom Shaders Patch > About & Updates` and then reading the "Currently Active" Shaders Patch Version ID.  
![](https://i.imgur.com/lKOfMSR.png)

[The Offical CSP Website](https://acstuff.ru/patch/) also has the IDs in the `Other Versions` sections if you need a ID for a version you don't have installed.
![](https://i.imgur.com/Upd4ZJl.png)
