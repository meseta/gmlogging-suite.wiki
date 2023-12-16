## Getting started

Where you would `throw` an exception, you can throw a new instance of Exception(), which can be checked for in the `catch` section using functions such as `is_instanceof`. Giving you finer control over selectively ignoring certain exceptions.

```gml
do_something = function() {
  ... lots of code here ...
  throw Exception("Could not do a thing");
}

try {
	do_something();
}
catch (_err) {
	if (is_instanceof(_err, Exception)) { // checks if we threw an GeneralException
		logger.info("Ignoring error");
	}
	else { // otherwise it must have been that normal GM runtime error
		throw _err; // rethrow the exception
	}
}
```

## Advanced usage

### Exception handler
The downside of using these new Exceptions is that gamemaker's normal error messages will tend to complain about not uncaught exceptions. To help with this, the Sentry instance contains an exception handler that will better format the error messages for you.

To use:
```gml
sentry = new Sentry("your dsn");
exception_unhandled_handler(setnry.get_exception_handler());
```

### Exception inheritance
Exceptions are designed to be inheritable, allowing you to check not only for a specific Exception, but to also check for one of a family of exceptions. In order to do so, you can create a new Exception constructor that inherits from another one. For example:

```gml
function InventoryException(_message) : Exception("Inventory Error", _message) constructor {
}

function InventoryFullException(_message) : Exception("Inventory Full", _message) constructor {
}

function InventoryEmptyException(_message) : Exception("Inventory Empty", _message) constructor {
}
```

Here, three custom exceptions have been defined, where `InventoryFullException` and `InventoryEmptyException` are children of `InventoryException` which is a child of `Exception` (provided by this package).

This allows you to do the following:

```
try {
	do_something_with_inventory();
}
catch (_err) {
	if (is_instanceof(_err, InventoryException)) {
		inventory.close();
	}
	else { // otherwise it must have been that normal GM runtime error
		throw _err;
	}
}
```

Here, if `do_something_with_inventory();` throws either `InventoryFullException` or `InventoryEmptyException` internally, we are able to catch it, and close the inventory, but re-raise on any other type of exception (such as gamemaker runtime exceptions).

`is_instanceof` checks whether the error is the given exception or any of its children.

### Logger integration
The Logger works with these exceptions, allowing you an easy way to log exceptions:

```
try {
	do_thing();
}
catch (_err) {
	logger.exception(_err)
}
```

Like other logging functions, `logger.exception()` can accept context variables in the second argument: `loger.exception(_err, {c: 123})`

By default the log level for exceptions is `Logger.ERROR``, this can be changed by providing a third argument `logger.exception(_err, undefined, Logger.INFO)`
