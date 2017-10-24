# Club Penguin Server - API

The Club Penguin Server API allows you to create your own Events/Commands to add within your custom Server instance.

## How to use the API
First add the jar/source to your project, then call the API variable retrieval method.
```
CPServerAPI.getAPI();
```

Then proceed to use the list of methods from below.


**Useful API methods**:
```
void load(boolean loadFromDatabase);

void registerServer(Server serverInstance);

void registerEvent(Event eventInstance);

void registerCommand(Command commandInstance);

Penguin getPenguin(int penguinIdentifier);

List<Server> getServers();

Server getServer(int serverIdentifier);
```


**List of APIs:**

These articles will explain more in-depth for how to utilize the methods above.

[Command API](command-api)

[Event API](event-api)

[Server API](server-api)