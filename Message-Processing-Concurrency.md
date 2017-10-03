JungleQueue supports processing multiple messages simultaneously. This is set during the bus configuration using ```WithMaxSimultaneousMessages()```
All messages for a given handler are processed in serial, but multiple messages will be processed in parallel.

## Processing Example
Given message M1 with handlers H1, H2, H3
Given message M2 with handlers H4, H5

Both message arrive at the same time, the handler flow may look like the following

|   | Time->  |   |   |
|---|---|---|---|
| M1 | H1 | H2 | H3 |
| M2 | H4 | H5 |   |

## Configuration Example
The following creates a bus that can process up to 5 messages in parallel.
```C#
QueueBuilder.Create("JungleQueue_Testing", RegionEndpoint.USEast1)
    .WithSimpleObjectBuilder()
    .UsingJsonSerialization()
    .UsingEventHandlersFromEntryAssembly()
    .WithMaxSimultaneousMessages(5)
    .CreateStartableQueue();
```