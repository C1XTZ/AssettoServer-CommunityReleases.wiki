# Application window closes on start
This ususally happens when the server crashes, it should always write to the latest log file in the `\logs` folder regardless.  
If it doesn't write to the log or you want to keep the window after it crashes you can do the following:
### Starting the server via PowerShell
**1. Navigate to the main folder of your server, **hold** shift and right click anywhere in the window then select `Open Powershell window here`**.  
![](https://i.imgur.com/uoRwiOc.png)  
**2. Type `./AssettoServer.exe` and hit Enter.**  
![](https://i.imgur.com/SDttDci.png)  
**3. The window will now stay so reading any errors should be easy.**  
![](https://i.imgur.com/FcvxBV0.png)  
To stop the server you can press `CTRL + C` while typing `./AssettoServer.exe` again will start it. No need to close/reopen the window.

# You must install or update .NET to run this Application
![](https://i.imgur.com/wWRYxkH.png)  
This error will prevent you from doing anything unless you install the proper ASP.NET 6 Runtime version for your system.  
Go over the steps in the **[installation steps](https://github.com/compujuckel/AssettoServer#installation)** again and make sure you installed the correct bundle.

# Could not register to lobby, CHECK YOUR PORT FORWARDING SETTINGS
By default you will need to open the following ports:  
| Port Range  | Protocols |
| ------------- |:-------------:|
| 9600 | TCP + UDP |
| 8081 | TCP |

If you are sure you have done this correctly, please search for how to forward ports with your exact router/vps on google.  
Keep in mind some ISP's and/or Router models do not allow Port forwarding.

# Could not update lobby
You can safely ignore this error. Kunos lobby updates are done every minute, if one of them fails it's not a big problem.

# No data.acd found for X
This error will be shown when `data.acd` cannot be found in the `\content\cars` folder for one or more cars. A checksum for `data.acd` is required to prevent people from cheating by modifying their car data.

If you want to allow players to modify their car data or ignore this warning you can do so by setting this in extra_cfg.yml:
```yml
IgnoreConfigurationErrors:
  MissingCarChecksums: true
```  
**Please note that this will not fix getting kicked for checksum fails!  
Either make sure you have the correct files on both server and client or remove the `data.acd` from every `\content\cars` folder to completely turn off car checksums** 

# No track params found for X
AssettoServer uses track coordinates and time zone for some features like live weather. At first server startup a list of known track params will be downloaded from here: https://github.com/ac-custom-shaders-patch/acc-extension-config/blob/master/config/data_track_params.ini.
When there is no entry in this file for your map this error will be shown. This should be fixed by creating a Pull Request on the linked repository and then forcing AssettoServer to redownload this file by deleting `cfg\data_track_params.ini` after the Request has been merged.

You can manually add an entry for your track in `cfg\data_track_params.ini`, but if you enable WeatherFX in `extra_cfg.yml`, time will not be in sync between server and client, unless you add that entry to `extension\config\data_track_params.ini` in your AC folder as well.

Additionally as of CSP version 0.1.78 you can also specify timezone, as well as latitude and longitude to ensure all clients will be in the same lighting conditions with the CSP extra server options: https://github.com/ac-custom-shaders-patch/acc-extension-config/wiki/Misc-%E2%80%93-Server-extra-options#timezone

If you want to ignore this error set this in extra_cfg.yml:

```yml
IgnoreConfigurationErrors:
  MissingTrackParams: true
```  
**Please note that this will not fix getting kicked for checksum fails!  
Either make sure you have the correct files on both server and client or remove the `surfaces.ini` from the `\content\tracks` and `\system\data\` folders to completely turn off track checksums**  

# No AI splines found. Please put at least one AI spline (fast_lane.ai) into
This error means that you set `EnableAi: true` in `extra_cfg.yml` but haven't provided a AI spline in the correct location.  
The error message also has the path the server is expecting you to put the file in it.  
For example `C:\Desktop\AC Server 0.49\content\tracks\shuto_revival_project_beta\ai\` should look like this:  
![](https://i.imgur.com/ZL3jExo.png)

# Could not find a part of the path for X
Same as the No AI spline found error above.

# Mismatched AI spline, AI spline is for track X
This means you're using a AI spline that is not made for the track you're currently using.  
Double check that you downloaded a spline that is compatible with your current track.

# AI Overbooking update - no AI slots available
This can have multiple causes.  
One is that you didn't assign cars as AI via the `entry_list.ini` (Read: https://github.com/compujuckel/AssettoServer#ai-traffic)  
Another common mistake is not setting `MAX_CLIENTS:` in `server_cfg.ini` high enough.

# Value cannot be null. (Parameter 'path')
This should only happen the first time you start a new server. If it doesn't go away remove `Path:` at the bottom of your `extra_cfg.yml`.

# YamlDotNet.Core.YamlException: Exception during deserialization
This is a syntax error in the `extra_cfg.yml`.  
It could be missing configuration values, a typo in a variable or a space somewhere it shouldn't be.  
If you copy pasted something make sure you copied everything (for example the `---` for plugin configs are not optional) and pasted it in the correct spot.  
If you really have no clue what you did wrong you can always delete the `extra_cfg.yml` and generate a new one by starting the server.

# IniParser.Exceptions.ParsingException: Unknown file format
This is a syntax error in the `entry_list.ini` or `server_cfg.ini`. It should also give you a hint as to what line has the error on.  
For example: `Couldn't parse the line: 'AI:auto'` would mean a line in `entry_list.ini` is written as `AI:auto` instead of `AI=auto`.

# Failed to bind to address: adress already in use
You're trying to run multiple server on the same ports. Either stop the server thats already running or choose different ports for the new one. Remember to also forward those ports.

# No plugin found with name
The plugin in the error message is either spelt wrong in `extra_cfg.yml` or doesn't have all its files in the `\plugins\` folder.

# OpenWeatherMap API key not set. Cannot enable live weather  
To get your API key a free account on https://openweathermap.org/ is required.  
Read: https://github.com/compujuckel/AssettoServer/tree/master/LiveWeatherPlugin

# AutoModerationPlugin: No lights kick does not work with missing track params
Either fix your `data_track_params.ini` See [#No track params found](https://github.com/C1XTZ/AssettoServer-CommunityReleases/wiki/Troubleshooting-Common-Errors#no-track-params-found-for-x)  
or set the following to `false` in the `extra_cfg.yml`.
```yml
# Kick players driving without lights during the night
NoLightsKick:
  # Set to false to disable
  Enabled: false
```
# Error trying to initialize SteamServer  
You need to either install steam fully or download the steamclient dlls and manually put them into the server folder.  
Read: https://wiki.facepunch.com/steamworks/Server_Library or click on "Owned" here: https://steamdb.info/app/1007/
that will install the libraries in your local Steam folder.