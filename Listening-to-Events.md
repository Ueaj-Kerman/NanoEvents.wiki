Listening is much simpler than making events, Listeners are declared in a properties file, same protocol as events
```json5
  ...
  "depends": { // example
    "fabricloader": ">=0.8.2+build.194",
    "minecraft": "1.15.2"
  }, // example
  "custom": {
    ...
    "nano:lst": "listener.properties" // this can be an array as well
    ...
  }
  ...
}
```
And in listener.properties
```properties
; MySumListener is the class that has the listener in it, the part after the # is the method name
; the signatures are automatically matched.
net.mymod.listeners.MySumListener#listen = "mymod:event"
```
We'll be continuing on the event example here
MySumListener.java
```java
public class MySumListener {
   // as of now, all listeners must be declared public
   // and they will always have to be static
   public static int listen(int sum) { // the method signature must match the invokers signature, or bad things will happen
      return sum + 4;
   }
}
```
And that's it.