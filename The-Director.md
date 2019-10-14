# Director Systems
## Basic
**Overview:** The director has several parts for organization. The base is where all of the data stored, Inputs are where the input scripts reside, and Logic is where the logic scrips reside. Most director scripts are children of MonoBehavior and can reside anywhere. Logic scripts however, use their own system for executing and scripts should reside under the Logic gameObject.
To get started you will need to add a few more things:
* Points (see setion below)
* input scripts

**Health Input example**
1. Create script that extends D_InputObject
2. in the Start method make sure to add base.Start();
3. in the update method add director.getData().getFloat("Health").value = yourFunction();
4. add the script to the Directors Inputs object (or anywhere you like)