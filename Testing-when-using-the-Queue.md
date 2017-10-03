IQueue is easily mockable for unit testing code. To make it easier, the JungleQueue.Testing package has been created. This package include a class called TestQueue. This queue logs messages sent via the queue during a unit test. In the unit test, the queue can verify if a message was sent or not sent.

## Methods
Reset() - Clears out the internal message queue and resets the queue for the next unit test
VerifySent(exp, X) - Verifies that a message that matches the given expression has been sent X number of times
VerifyNotSent(exp) - Verifies that a message that matches the given expression has not been sent

## Examples
```C#
void TestTheThing()
{
    TestQueue queue = new TestQueue();
    Thing thing = new Thing(queue);
    thing.doTheThing();
    queue.VerifySent<Message1>(x => x.ID == 12 && x.Value == "Thing", 2);
    queue.VerifyNotSent<Message1>(x => x.ID == 13);
    queue.VerifyNotSent<Message2>(x => true);
}
```
The above does the following:
1. Confirms that a single message of type Message1 with property ID set to 12 and Value set to "Thing" was sent
2. Confirms that a message of type Message1 with property ID set to 13 was not sent
3. Confirms that a message of type Message2 was not sent