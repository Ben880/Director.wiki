since the goal is to make the director addable to a game at any point the director does not handle your gameplay variable like health. Instead you should add a simple script to update the directors data.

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