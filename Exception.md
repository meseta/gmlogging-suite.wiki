## Getting started

Where you would `throw` an exception, you can throw a new instance of Exception(), which can be checked for in the `catch` section using functions such as `exception_is` and `exception_is_exactly`. Giving you finer control over selectively ignoring certain exceptions.

```gml
do_something = function() {
  ... lots of code here ...
  throw GeneralException("Could not do a thing");
}

try {
	do_something();
}
catch (_err) {
	if (exception_is_exactly(_err, GeneralException)) { // checks if we threw an GeneralException
		logger.info("Ignoring error");
	}
	else { // otherwise it must have been that normal GM runtime error
		exception_rethrow(_err); // rethrow the exception
	}
}
```

## Advanced usage

### Exception handler
The downside of using these new Exceptions is that gamemaker's normal error messages will tend to complain about not uncaught exceptions. If you can't live with that, a simple global exception handler has been provided which will do some formatting of the message, allowing you to see more consistently formatted error messages, though they don't look as visually nice as the normal ones.

Simply use:
```gml
exception_unhandled_handler(exception_handler);
```

To register it.

Note: the decoding functionality is already built into the `sentry.exception_handler`, so if you use the sentry one, you don't need to use this one. The sentry one has more formatting options than this one does.

### Rethrowing exceptions
Exceptions help you to selectively check for a specific Exception, however, you will want to rethrow any exceptions that you don't care about, so the game can continue to generate a normal error which you canu se to track down bugs. Failing to rethrow exceptions you don't want to catch can hide real bugs that should be fixed. You can either `throw _err` or use `exception_rethrow(_err);` the difference is `exception_rethrow()` will wrap the `_err` with a `RuntimeException` if it is gamemaker's own runtime errors. This helps with consistency in formatting, and allow you to check for `RuntimeException` further up.

### Exception inheritance
Exceptions are designed to be inheritable, allowing you to check not only for a specific Exception, but to also check for one of a family of exceptions. In order to do so, you can create a new Exception constructor that inherits from another one. For example:

```gml
function InventoryException(_err) : GeneralException(_err) constructor {
	array_push(__inheritence, script_get_name(InventoryException))
}

function InventoryFullException(_err) : InventoryException(_err) constructor {
	array_push(__inheritence, script_get_name(InventoryFullException))
}

function InventoryEmptyException(_err) : InventoryException(_err) constructor {
	array_push(__inheritence, script_get_name(InventoryEmptyException))
}
```

Here, three custom exceptions have been defined, where `InventoryFullException` and `InventoryEmptyException` are children of `InventoryException` which is a child of `GeneralException` (provided by this package).

This allows you to do the following:

```
try {
	do_something_with_inventory();
}
catch (_err) {
	if (exception_is(_err, InventoryException)) {
		inventory.close();
	}
	else { // otherwise it must have been that normal GM runtime error
		exception_rethrow(_err);
	}
}
```

Here, if `do_something_with_inventory();` throws either `InventoryFullException` or `InventoryEmptyException` internally, we are able to catch it, and close the inventory, but re-raise on any other type of exception (such as gamemaker runtime exceptions).

`exception_is` checks whether the error is the given exception or any of its children. (Actually, specifically it's checking if the given exception is in a list of ancestors of the error, which is why the `array_push` _must_ be inside the constructor of the custom exception)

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

By default the log level for exceptions is LOG_ERROR, this can be changed by providing a third argument `logger.exception(_err, undefined, LOG_INFO)`

## Sentry integration
When the sentry global error handler is registered using `exception_unhandled_handler(sentry.exception_handler);`, these new Exceptions will render correctly in the log messages.