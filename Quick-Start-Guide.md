# Overview
**Next Section:** [Setting Up The Director](https://github.com/Ben880/Director/wiki/Quick-Start-Guide/_edit#setting-up-the-director)   
### Overview of the Director
The director receives external data through input scripts and stores it in a custom dictionary as a float. This data can then be used to configure Spawn Controllers, along with other settings, to spawn objects at specified points.   
### Inputs
Under the Input section is where the scripts that update the directors data are located. The director has its own set of data that needs to be update thus you will need scripts to do things like update the director's value for health to match your copy. This is to make sure the director has no hindrance to development when added to a project. 
### Spawn Controllers
Under the `SpawnControllers gameObject` of the director prefab is where most of the configuration will happen for the director. To add a spawn controller add a `D_SpawnController` script to a game object under the `SpawnControllers gameObject` and configure it.    
**Note:** `D_SpawnController` extends `MonoBehavior` and can be placed anywhere.
### Points
Points are in world locations that can be added in for the director to interact with. Most of the directors functionality will use these to control the spawning or enabling of objects. These are just sphere prefabs with some special scripts (`Extends D_PointObject`) and a tag to specify what that point is in charge of, for example, the `Health` tag inside the script indicates the point spawns health. To use add one of the point prefabs to your scene and configure any scripts through the editor.    
**For info on:** creating, placing, and editing specific points see the [Points Page](https://github.com/Ben880/Director/wiki/Points).     
### Zones
Zones can be used to determine which points the director can use. To use add the zone prefab to the scene and adjust it to cover the area you desire. When the player enters the zone the director will automatically determine which points reside inside the zone. All logic set to use zones will now only spawn objects that are in the same zone as the player.    
**Notes:** 
* Zones can overlap but whenever a player enters a new zone only the points in that new zone will be usable by the director
* Zones can cause lag spikes when entering if there a lot of points
### Script Descriptions
**D_Director:** main director class. Configuration is not yet supported.   
**D_Flags:** Sores flags for the director to use (mainly a debug flag).   
**D_Data:** Sores floats for the director to use. These floats are the main source of director decisions.   
**D_SpawnTracker:** Tracks how many of each type of item has been spawned.   
**D_ToggleDebug:** In charge of toggling debug flag in director when `F1` is pressed.   
**D_DetectSeen:** Detects when a point is seen by the main camera.   

# Setting Up The Director
### What you will need
1. D_Director prefab ([The Director Page](https://github.com/Ben880/Director/wiki/The-Director))
2. A few SpawnPoint prefabs ([Add Page](https://github.com/Ben880/Director/wiki/))
3. One StartPoint prefab ([Add Page](https://github.com/Ben880/Director/wiki/))
4. One EndPoint prefab ([Add Page](https://github.com/Ben880/Director/wiki/))
5. An input script for health (see [Input Scripts Page](https://github.com/Ben880/Director/wiki/Input-Scripts))   
(**note:** if you have UFPS skip this and enable the D_HealthInput script)
### What to configure 
1. The `D_SpawnController` scripts under the `Spawn Controller gameObjects`. 
2. The `SpawnPoints` and make sure they have `prefabs `or `gameObjects `(See below).

### Creating a Health Input Script
1. Create script that extends D_InputObject
2. in the Start method make sure to add base.Start();
3. in the update method add director.getData().getFloat("Health").value = yourFunction();
4. add the script to the Directors Inputs object (or anywhere you like)
### Configuring the Spawn Controllers 
**Spawn Type**
* Spawn Type: determines what type of object the script will spawn     

**Spawn Quantity Rules**
* Spawn Quantity: determines how many items will be spawned for each time the conditions are true. (`Single`, `Batch`, `Stream`)
* Base Batch Quantity: determines how many items will be spawned for batch spawning       

**Spawn Location Rules**
* Ignore Seen: if checked the director will use spawn points that the player has seen
* Spawn Location: determines how the points should be selected from the world (`Range`, `Zone`, `Random`)
* Min/Max range: bounds on the range option for Spawn Location    

**Spawn Selection Rules**
* Spawn Selection: determines the order of checking available spawn points (`Closest To Player`, `Closest To Player and End`, `Random`, `First`)      

**Spawn Controller Script in Editor**    
![Spawn Controller Config](https://github.com/Ben880/Director/blob/master/Images/SpawnControllerConfig.PNG)
### Configuring SpawnPoints
**Spawn points need the following**
1. A `PointObject` tag assigned in the `gameObject` section
2. A `spawn`/`enable` script
3. A `gameObject` or a `Prefab` assigned under the `spawn`/`enable` script

**Configuration**
* Spawn Type: defines what type of object the point is spawning
* Delete After Spawn: not used?
* Ignore Spawnable: Ignores if point has already spawned an object and will continue to allow spawning
* Ignore Seen: Ignores weather or not the point has been seen and will spawn even if the player has seen the point
* Ignore Zone: Ignores weather or not the point is in the zone and will spawn even if the the point is outside of the zone.