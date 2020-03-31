### Communication 

**Sending a packet:**
* Create a DataWrapper instance
* Create one of the predefined Protobufs accepted by the DataWrapper
* Add required info to the predefined Protobuf and add that to the DataWrapper
* call the method `Communication.sendToServer(DataWrapper);`
* for more info on see Data Wrapper

**Data Wrapper:** 
* The `DataWrapper` class is compiled using the Protobuf compiler for C# from the `Data.proto` file into the `Data.cs`.
* The DataWrapper takes one other pre-defined Ptotobuf type to see a list of available types see the Data.cs file
* For adding Protobufs edit and compile the Data.proto file

**Closing the connection:** closing the connection is handled by the `OnApplicationQuit()` method. This is called automatically when the Unity game stops.

**Creating the connection:** the connection is handled by the ServerConnection class and is started automatically when the Unity game starts. To edit the IP and port of the server edit the NetworkConfig.cs file

