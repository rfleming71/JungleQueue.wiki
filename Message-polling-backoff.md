### Support for polling backoff was added in v1.2

To reduce the number of hits to SQS, the queue using an exponential backoff delay when getting empty receives. As of version 1.2, the maximum delay between calls to the queue is ~1.5 minutes.
After a message is received, the algorithm resets to a 0 ms delay and increases with each empty receive after that.