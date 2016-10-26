# jFlux
This is a [Java](http://java.com) version of [Flux Architecture](https://facebook.github.io/flux/docs/overview.html), similar concepts applied.

Key components are 
* Action 
* Dispatcher 
* Event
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
   ...
   MyDispatcher(PlatformHelper platformHelper, Store... stores) {
     super(platformHelper, stores);
   }
   ...
   public void doSomething(String param, SomeData someData, ...) {
       // create action and dispatch it, needs to be run on ui-thread
       Action action = ...
       dispatch(action);
   }
   ...
}
```
## Event
An immutable object emitted by ```Store```

```java
 Event event = new Event.Builder()
             .set(EVENT_TYPE, "someEventType")
             .set(DATA, ...)
             .build();
```


## Store
Perform all laborious tasks, runs on a non-ui thread. 

```java
public class MyStore extends Store {
   ....
   MyStore(PlatformHelper platformHelper) {
      super(platformHelper);
   }
   ...
   protected void callback(Action action) {
       // run in a non-ui thread
       ...
       switch(action.get(ACTION_TYPE)) {
         case "someActionType":
            // do long-running operations and obtained information 
            // needed by the UI (View), this will inform the View's onEvent(...)
            // method, which will always be executed in ui-thread
            emitEvent(new Event.Builder()
                       .set(EVENT_TYPE, "someEventType")
                       .set(DATA, ...)
                       .build());
            break;
         ...
       }
   }
   ...
}
```


## View / UI
implements ```View``` interface, allowing it to received events from ```Store```, automatically runs on UI-thread.

```java
public class MyView extends JPanel implements View, ActionListener, Lifecycle {
     ...
      // Lifecycle init(), runs in UI-Thread, invoked before UI is made visible
     public void ready() {
         // Grab MyStore from eg. a Singleton
         MyStore myStore = ... 
         myStore.register(this);
     }
     ...
     // Lifecycle's destroy(), invoked before UI to to be removed, run on UI-Thread
     public void destroy() { 
        MyStore myStore = ...
        myStore.unregister(this);
     }
     ...
     public void actionPerformed(ActionEvent e) {
         // Grab Dispatcher from eg. a singleton
         MyDispatcher myDispatcher = ....
         myDispatcher.doSomething(...);
     }
     ...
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
     ...
}  
```

# Gluing it all together, the Glue Works
Pick a ```PlatformHelper``` and glue it up with ```Store``` and ```Dispatcher```
```java 
public class MySingleton {
 ...
 // jvm will ensure this is thread-safe, through lazy init of class metadata, essentially like a exclusive lock 
 static class Holder {
     static final PlatformHelper swingPlatformHelper =  new SwingPlatformHelper();
     // or any of the followings 
     // static final PlatformHelper javaFxPlatformHelper = new JavaFxPlatformHelper();
     // static final PlatformHelper androidPlatformHelper = new AndroidPlatformHelper();

     static final MyStore myStore = new MyStore(platformHelper);
     static final MyDispatcher myDispatcher = new MyDispatcher(platformHelper, myStore, myStore2, ...);
 }
 public static MyStore myStore() {
    return Holder.myStore;
 }
 public static MyDispatcher myDispatcher() {
    return Holder.myDispatcher;
 }
 ...
}
```

