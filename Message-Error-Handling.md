# Transactions
All messages are processed inside of a transaction scope. If a message handler throws an exception, the transaction is rollback, otherwise it is committed. All handlers must return successfully for the transaction to be committed. Any messages published in the handlers are only published once the transaction has been committed.

# Message Error handlers
Messages that have error'ed out more than the retry count will trigger the fault handler for the message.
## Specific Message Handlers
To handle errors for specific event message, add handler that implements the ```IHandleMessageFaults<IMessageType>```. This will be called only when a message of the given type fails to process.

## General Message Handlers
You can also implement the ```IHandleMessageFaults<TransportMessage>```. This will be called when any message fails, including exceptions in processing or parsing.