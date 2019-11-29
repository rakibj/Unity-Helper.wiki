# EventSystem_Native
It contains a framework to use C# event system (not UnityEvents). C# event system is more optimized in most cases than Unity Event System. Unless you want to drag and drop references in Unity Editor as a listeners, this is the better way to implement Events

## GameEvents.cs
This is the class where events are declared. It is a static class so it doesn't have to be attached with a Gameobject and it doesn't inherit Monobehaviour. It can persist among scenes. It's content will be different based on project

There are 3 steps to this
1. Declare an event 
1. Invoke it from somewhere
2. Add listener for this event

### 1. Declare an event
A simple event declaration looks like this

`public static event Action NoArgumentEvent;`


As this is a delegate we can't invoke it from outside this class. To resolve this we create a static function that will Invoke this event and we will call this new method from outside class to invoke the event. The function looks like this

`public static void OnNoArgumentEvent() 
 {
      NoArgumentEvent?.Invoke();
 }`

