JungleQueue support emitting statistics about each message processed. To get message statistics, create a handler with the interface ```JungleQueue.Interfaces.IWantMessageStatistics``` and register the handler with the object builder. There can be multiple handlers registered. They will be called in serial after message processing is completed.

# Error handling in the handler
The statistics handler is outside the message transaction scope. If a handler throws an exception, it will **not** cause the message to be reprocessed, nor will the handler be retried. If a handler throws an exception, statistics processing stops and further handlers are not called.

# IMessageStatistics
### MessageType
This is the message type taken from the message attributes.

### HandlerRunTime
Total handler processing time for the message. If the message could not be parsed, this property is null.

### MessageLength
Total length, in bytes, of the message. This excludes any message attributes.

### Success
Indicates if the message was successfully processed.

### PreviousRetryCount
The number attempts made to process this message **before** the current attempt.  
IE If this is the forth attempt to process a message, this value is three.

# Example
```C#
class StatsTracker : IWantMessageStatistics
{
    public Task ReceiveStatisitics(IMessageStatistics statistics)
    {
        Console.WriteLine("Type: {0} - Successful: {1} - Runtime: {2}", statistics.MessageType, statistics.Success, statistics.HandlerRunTime.TotalMilliseconds);
        return Task.CompletedTask;
    }
}
```