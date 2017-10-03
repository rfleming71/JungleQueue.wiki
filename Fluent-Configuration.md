JungleQueue has a fluent API for helping setup the queue configuration.
To start the configuration, call the Create method on the QueueBuilder class. See the configuration page for details on what each setting controls.

## Full Example
```C#
QueueBuilder.Create("JungleQueue_Testing", RegionEndpoint.USEast1)
    .WithSimpleObjectBuilder()
     .UsingJsonSerialization()
     .EnableMessageLogging()
     .SetSqsPollWaitTime(14)
     .UsingEventHandlersFromEntryAssembly()
     .WithMaxSimultaneousMessages(5)
     .CreateStartableQueue()
```