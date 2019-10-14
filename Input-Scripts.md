## Description
The goal is to make the director addable to a game at any point in development. Because of this the director does not handle variables like health, ammunition, or other variables related to your game-mechanics. Instead you need to add a simple script to update the directors data.
### Health Input Script Example
1. Create script that extends D_InputObject
2. in the Start method make sure to add `base.Start();`
3. in the update method add `director.getData().getFloat("Health").value = yourGetFunction();`
4. add the script to the Directors Inputs object (or anywhere you like)
## Accessing Variables
* Add the following your variables field `DirectorObjects director = new DirectorObjects()`
* Anywhere else you can now read/write the variables with `director.getData().getFloat("Variable Name").value`
## Data Names
The director assigns names to values for easy access. 
#### Variables That Need Inputs
* Health
#### Variables Handled by the Director
* Total Distance
* Traversed Distance
* Total Time
* Checkpoint Time