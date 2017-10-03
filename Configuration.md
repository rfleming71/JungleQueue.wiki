JungleQueue is configured via the QueueConfiguration object. This class is located in JungleQueue.Configuration. The defaults are assumed when using the [[fluent API|Fluent Configuration]].

### QueueName
This is the name of the SQS queue in AWS. This is the queue that will be polled when receiving messages. The error queue will be names <QueueName>_Dead_Letter  
**No default**

### Region
AWS region that the queue will live in  
**No default**

### RetryCount
Number of times a message is retried before being moved into the error queue and fault handlers called on it. 
*As of version 1.0 this is only set when the queue is created. To change this number, the queue currently needs to be edited manually*  
**Default: 5**

### MaxSimultaneousMessages
Total number of messages that can be run in parallel. *See [[Message Processing Concurrency|Message Processing Concurrency]] for more details*  
**Default: 1**

### SqsPollWaitTime
Length of time for the SQS client to long poll for.  
**Default: 14**

### Handlers 
Collection of message handlers organized by the message type. These types will be instantiated and called when a message is received.  
**Default: Empty**

### FaultHandlers 
Collection of fault handlers organized by the message type. These handlers are called when a message is moved into the error queue.  
**Default: Empty**

### MessageLogger
Object called whenever a message is sent or received from the queue.  
**Default: NoopMessageLogger**

### ObjectBuilder
Builder called to create the message handlers when a message is received.  
**No default**

### MessageSerializer
Object that serializes and deserializes messages being sent and received from the bus.   
**No default**