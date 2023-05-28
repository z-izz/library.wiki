# How to log an event

Events are defined by a `Rary.LoggableEvent` class. `LoggableEvent` provides a base for a system event. It includes `eventUuid`, `eventType`, `eventTimeStamp`, `eventData`, and `eventCaller`.

## LoggableEvent fields and methods

* `int eventUuid` - A unique identifier for the event. This is handled automatically.
* `EventLogger.LogType eventType` - An enum variable that defines the type of the current event.
* `string eventTimeStamp` - This defines when the event happened. This is handled automatically by `Cosmos.Core.CPU.GetCPUUptime()`.
* `string eventData` - Basically an event message, although this can be anything since there is no specification for an event viewer.
* `string eventCaller` - This defines what triggered the event.

## Creating an event

You can create a new event by creating an instance of the `Rary.LoggableEvent` class.

Here's an example:

```cs
Rary.LoggableEvent newEvent = new Rary.LoggableEvent(Rary.EventLogger.Error, "This is saved in eventData", "This is saved in eventCaller");
```

Let's quickly go over everything in that example.

* `Rary.LoggableEvent newEvent` defines a new variable of type `Rary.LoggableEvent`.
* `new Rary.LoggableEvent` defines a new instance of the `Rary.LoggableEvent` class.
* `Rary.EventLogger.Error` defines that this new instance should be of type `Error` in `Rary.EventLogger`
* `"This is saved in eventData"` defines the data of the event.
* `"This is saved in eventCaller"` defines the caller of the event.

## Actually logging

While we created an event, it isn't added to the global log.

We can log a `LoggableEvent` instance by using `Rary.EventLogger.LogEvent()` method.

Example:
```cs
Rary.LoggableEvent newEvent = new Rary.LoggableEvent(Rary.EventLogger.Error, "This is saved in eventData", "This is saved in eventCaller");
Rary.EventLogger.LogEvent(newEvent);
```

In this example, it's literally the previous example, but with a method call that adds the event to the global log.

That's it.