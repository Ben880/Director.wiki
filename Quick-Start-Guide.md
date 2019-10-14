# Director Systems
## Basic
To get started you will need to add a few things your scene:
* D_Director prefab ([The Director Page](https://github.com/Ben880/Director/wiki/The-Director))
* Point prefabs (See section below for more info)
* input scripts since the goal is to make the director addable to a game at any point the director does not handle your gameplay variable like health. Instead you should add a simple script to update the directors data.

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

**Usage:** add one of the point prefabs to your scene and configure any scripts through the editor. 

[Points Page](https://github.com/Ben880/Director/wiki/Points)

## Zones
**Overview:** Zones can be used to determine which points the director can use.

**Usage:** Add the zone prefab to the scene and adjust it to cover the area you desire. When the player enters the zone the director will automatically determine which points reside inside the zone. All logic set to use zones will now only spawn objects that are in the same zone as the player

**Notes:** 
* Zones can overlap but whenever a player enters a new zone only the points in that new zone will be usable by the director
* Zones can cause lag when entering: since the director has to check each point inside the zone depending on how many points you have in a scene this may take a moment. The main issue is a list of all points are passed to several parts of the director which the GC then has to clean up and will lag when it does so. This issue is being looked into.