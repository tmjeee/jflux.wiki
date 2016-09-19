# jFlux
This is a [Java](http://java.com) version of [Flux Architecture](https://facebook.github.io/flux/docs/overview.html), similar concepts applied.

Key components are 
* Action 
* Dispatcher 
* Store
* View / UI


## Action
An immutable object passed to Dispatcher.

```java
Action action = new Action.Builder()
        .set(ACTION_TYPE, "someActionType)
        .set(DATA, new SomeData(...))
        .build();
```

## Dispatcher
A singleton global entry point for all interactions from UI (View). To be called from UI-thread, expects so as well.

```java

public class MyDispatcher extends Dispatcher {
 
   public void doSomething(String param, SomeData someData, ...) {
       // create action and dispatch it, needs to be run on ui-thread
       Action action = ...
       dispatch(action);
   }
}
```

## Store
Perform all laborious tasks, runs on a non-ui thread. 

```java
public class MyStore extends Store {
   protected void callback(Action action) {
       // run in a non-ui thread
       ...
       switch(action.get(ACTION_TYPE)) {
         case "someActionType":
            // do long-running operations and obtained information 
            // needed by the UI (View)
            emitEvent(new Event.Builder()
                       .set(EVENT_TYPE, "someEventType")
                       .set(DATA, ...)
                       .build());
            break;
         ...
       }
   }
}
```


## View / UI
implements ```View``` interface, allowing it to received events from ```Store```, automatically runs on UI-thread.

```java
public class MyView extends JPanel implements View {

     public void onEvent(Event e) {
       // will always be in UI-Thread
       String eventType = e.get(EVENT_TYPE);
       WhateverData whateverData e.get(DATA); 
       switch(eventType) {
          case "someEventType":
             textField.setText(whateverData.getWhateverTxt());
             ...
          break;
       }
     }
}  
```

# Gluing it all togenter, the Glue Works


