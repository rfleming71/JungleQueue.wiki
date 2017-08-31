To enable message logging for the queue, during configuration call ```.EnableMessageLogging()```. This will write all messages to a logger named JungleQueue.MessageLogger.[Recieve|Publish] at the info level.

## Sample configuration
```
QueueBuilder.Create("JungleQueue_Testing", RegionEndpoint.USEast1)
.WithSimpleObjectBuilder()
.UsingJsonSerialization()
.EnableMessageLogging()
.WithMaxSimultaneousMessages(14)
.UsingEventHandlersFromEntryAssembly()
.SetNumberOfPollingInstances(1)
.CreateStartableQueue();
```