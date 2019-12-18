In some projects, there are certain routines that run at a specific time interval (either days, hours, or minutes). We usually call this "Scheduled Tasks".

Several times, these tasks must be performed on the server, and for this, the framework has a feature that will help you.

Basically, the framework provides a very interesting mechanism for executing autonomous and asynchronous code routines scheduled on the server. Let's see how this happens.

Create a class in your project where your routine will be executed. Let's create as an example a hypothetical routine that sends XML files anywhere

This class must extend the abstract class **"ScheduledTask"**, located in the namespace **"MobileAppServer.ScheduledServices"**

```C#
    public class SendXMLFiles : ScheduledTask
    {
        public SendXMLFiles()
            : base("SendXMLFiles", true, new ScheduledTaskInterval(0, 0, 5))
        {
        }

        public override void RunTask()
        {
            Console.ForegroundColor = ConsoleColor.Cyan;
            Console.WriteLine("Sending XML Files");
            Console.ForegroundColor = ConsoleColor.DarkGray;
        }
    }
```

Let's better understand the anatomy of this class (which by the way is quite simple):


```C#
     //abstract ScheduledTask constructor
     public ScheduledTask(string taskName, bool runOnServerStart, ScheduledTaskInterval interval)
```