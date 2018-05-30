# Naming Objects

The framework expects to find objects with very specific names.
Naming the objects a standard format allows the scripts to access the range
objects in an organized manner, without some list somewhere that has to be
updated if target or lane count is changed. 

Take for example this target: **r1_target_l3_t7**

In a nutshell, read it in reverse: this is **target 7** on **lane 3** of **type target** on **range r1**.

### Element 1: Range Tag
**r1** is the range tag of this range. 

This naming syntax is the reason range tags exist, so objects can be associated with a particular range. 

### Element 2: Object function
**target** indicates the function of this object on the range. 
This has to be one of several specific strings:
* **ctrl** - The control or "brain" object for the range. This object is what the actions to control the range are added to, and is also used to store script variables. There is only one ctrl object per range. It can be any kind of object, but I'd recommend something that indicates interaction. Location does not matter.
* **trg** - A trigger encompassing the whole area that players may occupy while using or observing the range. When a player enters this trigger, the UI showing that range's info will appear. Don't overlap triggers for different ranges, otherwise multiple UIs could try to open at once and the timespace continuum may implode. There is only one trigger per range. The trigger must have the following settings: 
  * Activation = Any Player
  * Activation Type = Present
  * Repeatable = True  
* **shootingPos** - Each lane has a shooting position. The closest player to this object within a few meters is shown as the shooter for the range on the UI. Currently it is purely cosmetic. The object can be anything, I have used actual shooting positions (ShootingPos_F) and helper spheres (Sign_Sphere100cm_F, etc) set to hidden. 
* **target** - A target, gets shot at. If using the "targets" range mode, a popup target that uses the "terc" animation must be used. If using the "spawn" mode, anything that can die can be used.

### Element 3: Lane Index
**l3** indicates the lane number of the object. Only targets and shooting positions have this. The index starts at 1.

### Element 4: Target Index
**t4** indicates the target's index on its lane. Only targets will have it. The index starts at 1.

***

Let's create an example range listing all its named objects:
It will be an automatic rifle range, so let's set the range tag to **"ar"** in the range init.
	
**One per range:**  
ar_ctrl  
ar_trg  
	
**One per lane:**  
ar_shootingPos_l1  
ar_shootingPos_l2  
etc...  
	
**Lane 1 targets:**  
ar_target_l1_t1  
ar_target_l1_t2  
etc...  
	
**Lane 2 targets:**  
ar_target_l2_t1  
ar_target_l2_t2  
etc...  
	
More lanes, etc.  