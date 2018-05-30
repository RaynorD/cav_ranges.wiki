Aside from the targets themselves, a range has several support objects which serve different functions. These objects (and the targets) must be set to very specific names in the editor. Before proceeding you should have decided on a range tag for your range in the [previous article](https://github.com/RaynorD/cav_ranges/wiki/Design-Your-Range-(createRange)), since it will be used in the name of every object on the range. 

### Why use special names?
Naming the objects a standard format allows the scripts to access the range objects in an organized manner, without having to maintain a separate list in a script somewhere.

## Control Object
![control object](https://i.imgur.com/ROxMku3.png)  

The control or "brain" object for the range. This object is what the actions to control the range are added to, and is also used to store script variables. There is only one ctrl object per range. It can be any kind of object, but I'd recommend something that indicates interaction. Location does not matter.

Name format: **(range tag)**_ctrl

## Trigger Area
![Trigger Area](https://i.imgur.com/jyl6hrT.png)  

A trigger encompassing the whole area that players may occupy while using or observing the range. When a player enters this trigger, the UI showing that range's info will appear. Don't overlap triggers for different ranges, otherwise multiple UIs could try to open at once and the timespace continuum may implode. There is only one trigger per range. The trigger must have the following settings:  
  * Activation = Any Player
  * Activation Type = Present
  * Repeatable = True

Name format: **(range tag)**_trg

## Shooting Positions
![Shooting pos](https://i.imgur.com/zsX507N.png)  

Each lane has a shooting position. The closest player to this object within a few meters is shown as the shooter on the range UI, and included in the chat log when a range is completed. Currently it is purely cosmetic. The object can be anything, I have used actual shooting positions (ShootingPos_F) and helper spheres (Sign_Sphere100cm_F, etc) set to hidden.

## Targets
![targets](https://i.imgur.com/k87vs2Z.png)  

A target, gets shot at. If using the "targets" range mode, a popup target (that uses the "terc" animation to popup) must be used. If using the "spawn" mode, anything that can die can be used.