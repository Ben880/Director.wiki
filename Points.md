## Points
**Overview:** Points are in world locations that can be added in for the director to interact with. Most of the directors functionality will use these to spawn or enable specified objects.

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
