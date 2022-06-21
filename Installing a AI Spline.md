It is possible to load one or more AI splines to provide AI traffic. Place `fast_lane` in the tracks `/tracks/<trackname>/ai` folder on your server and set `EnableAi` to `true` in `extra_cfg.yml`. The default AI settings have been tuned for Shutoko Revival Project, other maps might require different settings.   
Example spline placement:  
![](https://i.imgur.com/ZL3jExo.png)   
**When requiring a CSP version, place it in the `/tracks/csp/<trackname>/ai` folder instead.**    


To allow AI to take a car slot you have to add a new parameter to the `entry_list.ini`:
```ini
[CAR_0]
MODEL=ktyu_c8_lav_s1
SKIN=04_gunmetal_grey/ADAn
BALLAST=0
RESTRICTOR=0
AI=auto
```
Possible values for the `AI` parameter are
* `auto` - AI will take the slot when it is empty, Players will be able to join in this slot.
* `fixed` - AI will always take the car slot, Players won't be able to join in this slot.
* `none` - AI will never take the slot (default), only Players will be able to join in this slot.

**Everything is case sensitive, for example `Ai=Auto` will NOT work**

When using `AI=auto` slots it is highly recommended to specify a `MaxPlayerCount` in `extra_cfg.yml` to make sure there is always a minimum amount of AI cars available.