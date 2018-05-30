The first step is to design the specifications for your range. These can of course be changed later, but we need to refer to some of these terms in the next section as you setup the mission. I recommend opening a text file and placing each of these into it as you go. 

### Rules
Whether you are creating a range from scratch or applying cav_ranges to an existing range, there are some rules to keep in mind that it must follow.
* All lanes must have the same number of targets. I recommend they are the same distance from the shooter but that is not required. 
* There's probably more rules I'm forgetting.

## Range Parameters
### Type
This value should reflect what general kind of range it is. There are currently two types available:
* **targets** - The usual practice range with targets that popup, and go down when they are hit. This type has a sequence, allowing you to raise targets sequentially, have the player engage each one, then tally the scores and show a qualification. Sequences and qualifications are both discussed more in depth later in this page.
* **spawn** - This type was designed around an anti-tank range, but could be used for other purposes. The targets are some kind of killable object, like a tank. Upon killing one of the targets, the score is increased. There is no sequence with this type; the range is reset manually via action.  

This value is the modular part of the framework. Code for other modules can be easily added down the road (which are planned).

### Title
This is simply the full name of the range as you want it to appear. "Rifle Range", for example.

### Tag
This is essentially the "variable" name of the range. It will be used in object names later, so keep it short. Maybe "rr" for rifle range, for example.

### Lane Count
The number of lanes your range has.

### Targets per Lane
The number of targets each lane of your range has. 

### Sequence

### Qualification Tiers