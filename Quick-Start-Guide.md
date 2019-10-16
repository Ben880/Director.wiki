# Overview
### Goal 
This guide will help you understand basic usage and set up the director to control health spawns in your scene.
### Overview of the Director
The director has the ability to control spawning or enabling of objects. To be able to do this it uses a point system (as in coordinate points in the scene). These are just sphere prefabs with some special scripts and a tag to specify what that point is in charge of, for example, the `HealthPoint` tag indicates the point spawns health. For more info on creating, placing, and editing specific points see the [Points Page](https://github.com/Ben880/Director/wiki/Points). Under the logic gameObject of the director prefab is where most of the configuration will happen for the director. Under the Input section is where the scripts that update the directors data are located. The director has its own set of data that needs to be update thus you will need scripts to do things like update the director's value for health to match your copy. This is to make sure the director has no hindrance to development when added to a project. 
# Setting Up The Director
To get started you need to add a few things to your scene:
1. D_DirectorBasic prefab ([The Director Page](https://github.com/Ben880/Director/wiki/The-Director))
2. A few SpawnHealth prefabs (See section below for more info)
3. A StartPoint and an EndPoint
4. input script for health (see below or [Input Scripts Page](https://github.com/Ben880/Director/wiki/Input-Scripts))
(**note:** if you have UFPS skip this and enable the D_HealthInput script)

After adding these you should configure the health spawning script under the logic portion of the director (See below). You should also take a look at the health points and make sure they are configured properly (See below).


### Creating a Health Input Script
1. Create script that extends D_InputObject
2. in the Start method make sure to add base.Start();
3. in the update method add director.getData().getFloat("Health").value = yourFunction();
4. add the script to the Directors Inputs object (or anywhere you like)
### Configuring the health script
**Spawn Location Rules**
* Ignore Seen: if checked the director will use spawn points that the player has seen
* Spawn Location: determines how the points should be selected from the world
* Min/Max range: bounds on the range option for Spawn Location

**Spawn Selection Rules**
* Spawn Selection: determines the order of checking available spawn points 

**Spawn Type Rules**
* Spawn Condition: based on player health when should health spawn. planned feature for controlling what types of health are spawned to keep player at health level
* Target Health: what health should the director try to keep the player at
* Force Spawn Threshold: when should the director ignore all other criteria and spawn health regardless
* Min/max range amount: if the director is using range spawn condition what how much above/below the target health is the lower/upper bound.

**Spawn Frequency Rules**
* Spawn Frequency: how often can we spawn points when thy are needed
* Min/Max time: range of the timer for spawning new health.
### Configuring HealthPoints
Ensure there is some type of spawn/enable script and configure options. Ensure there is a gameObject assigned or a prefab depending on the script type.
 
# Points
**Overview:** Points are in world locations that can be added in for the director to interact with. Most of the directors functionality will use these to spawn specified objects.

**Usage:** add one of the point prefabs to your scene and configure any scripts through the editor. 

**More Info:** [Points Page](https://github.com/Ben880/Director/wiki/Points)

# Zones
**Overview:** Zones can be used to determine which points the director can use.

**Usage:** Add the zone prefab to the scene and adjust it to cover the area you desire. When the player enters the zone the director will automatically determine which points reside inside the zone. All logic set to use zones will now only spawn objects that are in the same zone as the player

**Notes:** 
* Zones can overlap but whenever a player enters a new zone only the points in that new zone will be usable by the director
* Zones can cause lag when entering: since the director has to check each point inside the zone depending on how many points you have in a scene this may take a moment. The main issue is a list of all points are passed to several parts of the director which the GC then has to clean up and will lag when it does so. This issue is being looked into.