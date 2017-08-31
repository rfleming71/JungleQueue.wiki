# Common Logging
Internally the queue is using Common.Logging for all it's logging operations. All logs are all of the form JungleQueue.*. See http://netcommon.sourceforge.net/docs/2.0.0/reference/html/ch01.html for examples on how to hook up your logging library of choice into common logging.

# Message handler logging
To support easier logging in the message handlers, a Common.Logging.ILog can be injected into the constructor and used to log the handler. Simply add ILog to your message handler constructor and use the logger are normal. The logger name is the full name of the message handler.
```C#
namespace ConsoleTestApp.Handlers
{
    public class Handler1 : IHandleMessage<TestMessage>
    {
        private readonly ILog _log;
        public Handler1(ILog log)
        {
            _log = log;
        }

        public void Handle(TestMessage message)
        {
            _log.Info("Starting message Handler 1"); // Will log out to ConsoleTestApp.Handlers.Handler1
            Thread.Sleep(5000);
            _log.Info("Finished message Handler 1");
        }
    }
}

```