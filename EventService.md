# EventService
Namespace: **ES.Tools.Core.Infrastructure** *(ES.Tools.Core)*

**EventService** provides an infrastructure for global events. You can publish events in any layer of your application and likewise register to listen to those events at any place in your application. This is a singleton class.

### Methods

**Subscribe&lt;T&gt;(sting name, Action&lt;T&gt; action)**

Subscribe to an event. A unique name for this event. The action is a method that will be invoked when the event is published. T is the type of the payload that will be provided by the event.

**Subscribe&lt;T&gt;(Type type, Action&lt;T&gt; action)**

Subscribe to an event. Provide the type your Model or ViewModel that is unique for this event. The action is a method that will be invoked when the event is published. T is the type of the payload that will be provided by the event.

**Unsubscribe&lt;T&gt;()**

Unsubscribe an event.

**Publish&lt;T&gt;(string name, T payload)**

Notify all subscribers. Provide the name of the event and the payload that will be passed on to the subscribers.

**Publish&lt;T&gt;(Type type, T payload)**

Notify all subscribers. Provide the type with which the event was registered and the payload that will be passed on to the subscribers.

### Usage

Subscribe to an event.

```CSharp
// Set a property whenever the progress is updated
EventServices.Instance.Subscribe<ProgressInfo>("Progress", new Action<ProgressInfo>(x => CurrentProgress = x.Progress));
```

Publish an event.

```CSharp
// Notify subscribers about the current progress
EventServices.Instance.Publish<ProgressInfo>("Progress", new ProgressInfo(75.0)));
```
