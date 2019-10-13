# Director Systems
## Basic
**Overview:** To start using the director add one of the D_Director prefabs to the scene. The director has several parts for organization. The base is where all of the data stored, Inputs are where the input scripts reside, and Logic is where the logic scrips reside. Most director scripts are children of MonoBehavior and can reside anywhere. Logic scripts however, use their own system for executing and scripts should reside under the Logic gameObject.
To get started you will need to add a few more things:
* Points (see setion below)
* input scripts: since the goal is to make the director addable to a game at any point the director does not handle your gameplay variable like health. Instead you should add a simple script to update the directors data.

**Health Example**
1. Create script that extends D_InputObject
2. in the Start method make sure to add base.Start();
3. in the update method add director.getData().getFloat("Health").value = yourFunction();
4. add the script to the Directors Inputs object (or anywhere you like)
### Data Names
* Health
* Total Distance
* Traversed Distance
* Total Time
* Checkpoint Time
## Points
**Overview:** Points are in world locations that can be added in for the director to interact with. Most of the directors functionality will use these to spawn specified objects.

**Usage:** add one of the point prefabs to your scene and configure any scripts through the editor. There are generally 2 types of scripts for theses points they either instantiate objects or enable them. 
* To use the enabler type drag the object you wish to place into its location and add its instance to the script. You can leave the object enabled the director will enable/disable it when the scene is loaded in play mode. 
* To use the instantiate type just add a prefab to the script configuration in the editor and change any other settings you desire (make sure the prefab is centered properly). The director now has the ability to instantiate the prefab at that location.
### Point Tags
* StartPoint 
    Access: DirectorObjects.getPoints().getStart()
    Overview: start of the level used to calculate distances
* EndPoint 
    Access: DirectorObjects.getPoints().getEnd()
    Overview: end of the level used to calculate distances
* HealthPoint 
    Access: DirectorObjects.getPoints().getHealth()
    Overview: Points for the director to spawn health 
* ItemPoint 
    Access: DirectorObjects.getPoints().getItem()
    Overview: points foe the director to spawn items such as ammunition, weapons, powerups
* HazardPoint 
    Access: DirectorObjects.getPoints().getHazard()
    Overview: points for the director to spawn things that damage the player
* ObstaclePoint 
    Access: DirectorObjects.getPoints().getObstacle()
    Overview: points for the director to spawn walls or other objects to block a route
* EnemyPoint 
    Access: DirectorObjects.getPoints().getEnemy()
    Overview: points for the director to spawn enemy or enemy like objects

## Zones
**Overview:** Zones can be used to determine which points the director can use.

**Usage:** Add the zone prefab to the scene and adjust it to cover the area you desire. When the player enters the zone the director will automatically determine which points reside inside the zone. All logic set to use zones will now only spawn objects that are in the same zone as the player

**Notes:** 
* Zones can overlap but whenever a player enters a new zone only the points in that new zone will be usable by the director
* Zones can cause lag when entering: since the director has to check each point inside the zone depending on how many points you have in a scene this may take a moment. The main issue is a list of all points are passed to several parts of the director which the GC then has to clean up and will lag when it does so. This issue is being looked into.