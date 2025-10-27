# Observer.getAll

### Observer.getAll( ) : Array

Gets an Array of all Observers that have been created (and not killed). This can be useful if, for example, your framework requires that you kill everything like on a routing change.

### Returns : Array[​](#returns--array "Direct link to Returns : Array")

An Array of Observer instances

### Details[​](#details "Direct link to Details")

Gets an Array of all Observers that have been created (and not killed). This can be useful if, for example, your framework requires that you kill everything like on a routing change. Like:

```
Observer.getAll((o) => o.kill());
```
