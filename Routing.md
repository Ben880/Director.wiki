### ProtoRouter

The ProtoRouter class handles all incoming protobufs and routes them to the registered route

**Registering a Route:**
* Use `GetComponent<ProtoRouter>().RegisterRoute(ProtobufEnumeration, Route);` 
* where `ProtobufEnumeration` is `DataWrapper.MsgOneofCase.Enum` 
* and `Route` is an instance of a class that extends `Routeable` 

**Setting up a Route:**
* The class you want to be a route should extend the `Routeable` class
* Add `public override void Route(DataWrapper wrapper)` to your class
* Register the route by following steps above or add the following to the awake function 

**Example:** `GetComponent<ProtoRouter>().RegisterRoute(DataWrapper.MsgOneofCase.ExecuteCommand, this);` 

This will register the current class to receive ExecuteCommand protobufs