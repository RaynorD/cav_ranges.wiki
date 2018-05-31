Welcome to the cav_ranges wiki!

Cav_ranges is a modular framework for practice target ranges in Arma 3. It allows you to setup a feature complete target range in just a few minutes.

![range](https://i.imgur.com/P0WqD4Y.png)

# Features

## Fully Modular Framework
Modular design allows multiple types of ranges to be configured and operated with common functionality.  

Current modules:
* **Popup Targets** - Animated targets are controlled via the scripts for traditional target ranges like rifle, pistol, and even grenade ranges.
* **Spawned Targets** - Targets are destroyed by the shooter and respawn, for example in an anti-tank range.

The common framework allows fast integration of new modules with completely different functionality, of which several are in development.

## Easy configuration
Extremely minimal syntax of configuration files allows end users to quickly dictate how ranges behave.

```
  ["Load your magazine",5],
  ["Assume a prone position and standby",3],
  ["Range is hot!",1],
  [[8],5],
  [[2],5],
  [[6,4],5],
  [[3,5],5],
```

## Automated Range Sequencing
Popup ranges become trivial to control, requiring only minimal information from the end user about what happens and how long.


## Range User Interface
A fully featured display shows live information about the range, including player scores, who's shooting, and qualification awards.  

![range ui](https://i.imgur.com/R9RI2if.png)