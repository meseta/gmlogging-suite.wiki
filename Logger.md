## Quickstart
The `Logger()` constructor can be instantiated at any time, and can be used for logging values to file or to the console. The simplest use case is:

```gml
logger = new Logger()

logger.info("hello this is a log")
logger.debug("Player location", {x: x, y: y})
logger.warning("Something is wrong")
```

The `logger.debug()`, `logger.info()`, `logger.warning()`, `logger.error()`, and `logger.fatal()` methods can be used at any time to log messages to the console (and to file if configured). It's up to you which one to use, though the following convention is common:

- DEBUG: for high-volume debugging data, where a large volume of data may be generated, for example player button input every step.
- INFO: important events that are useful for understanding the flow of events in your game, such as state machine state changes.
- WARNING: for unusual events that may indicate some code is not doing what it is meant to be doing, for example a player trying to drop an inventory item they don't own
- ERROR: for when there are game breaking problems, and where the game crashing would be expected
- FATAL: for when the game should stop now. Use of FATAL is rare, but may be useful in some cases to mark features that are in development, during early development

## Advanced usage
### Sentry integration
The Logger can be used with Sentry, to automatically store log values as breadcrumbs. This is a very convenient way of handling breadcrumbs, as you can add log information to your game as you would normally do to help with testing and debugging while in development, and automatically these will become context points of information that are added to error reports.

```gml
sentry = new Sentry("https://############################(at)#######.sentry.io/#######");

logger = new Logger().use_sentry(sentry);
```

In its default configuration, Logger will only insert breadcrumbs, but will not cause any reports to be sent. However, providing `true` as the second argument: `.use_sentry(sentry, true)` will cause Logger to call Sentry's `send_report` whenever `logger.error()` is used. This is useful to avoid having to explicitly add sentry-reporting code across your game.

Note: `logger.fatal()` will not trigger a report to be sent.

### Context variables
Each of the log functions are able to accept an additional struct containing extra variables. This makes it easy to output the value of variables. For example, where before you might write:

```gml
show_debug_message("Attacked at X: " + string(x) + " Y: " + string(y) + " Health: " + string(health));
```

You can now write:
```gml
logger.info("Attacked", {x: x, y: y, health: health})
```

Your output console will look something like this:
```
2021-11-04 21:06:26  [info  ][logger] Attacked              x=13.35  y=53.39 health:50
```

When used with sentry, these context variables will be added to breadcrumbs, and become part of error reports.

### Binding context variables
Variables can be bound permanently to loggers, allowing any logs issued by the logger to include these variables automatically.

```gml
root_logger = new Logger()

player_logger = root_logger.bind({who: "player"})
enemy_logger = root_logger.bind({who: "enemy"})

player_logger.info("hit!", {attack: 10})
enemy_logger.info("ouch!", {damage: 10})
```

In the above example, every time `player_logger` is used to log, `who=player` will be included in the context variables, while every time `enemy_logger` is used, `who=enemy` will be included in the context variables. `root_logger` remains unchanged and can be used as normal.

This use of binding makes it easier to distinguish the context of the log message. It would not be unusual to include a separate bound logger for different instances.

Calling `bind()` creates a new logger while binding the context variables to it. The new logger is a different logger instance. If you need to bind new values to a logger but want to keep using the variable name, you will want to reassign it the same variable:

```gml
my_logger = my_logger.bind({blah: "blah"})
```

Similarly, `unbind()` creates a new logger with a variable removed, without touching the original logger. Reassign it to the same variable if you want to use the new logger it the old one's place.

Note: while binding and unbinding creates new loggers each with their independent context, the new loggers will stil attempt to use the grandparent logger's file writing functions. This allows all the loggers to write to a single log file.

### Named loggers
Loggers also have names. You can override the default logger name using `new Logger("frank")` when creating a root logger, or `logger.bind_named("frank", {a: 123})` when binding.

The logger name will show in the output log messages, as well as in breadcrumbs and error reports sent to sentry.

Note: the root logger, `new Logger("frank")` can also accept bound variables in the second argument `new Logger("frank", {b: "xyz"})`

### console.log() and logger.stacktrace()
For javascript lovers the `log()` method does the same thing as `info()`, meaning you can have your `console.log()` back by naming your Logger variable `console`

```gml
console = new Logger();

console.log("hello");
```

An extra version of `debug()` is available called `stacktrace()`, which does the same thing as `debug()` but additionally includes a stacktrace.

### exception()
A function is used to make it easy to log the error messages from an exception during a try/catch:

```gml
try {
  do_something()
}
catch (_err) {
  logger.exception(_err);
}
```

By default, the log level of the exception is "error", but can be changed: `logger.exception(_err, Logger.WARNING)`.

The `exception()` method can work with the new Exception object that's part of this package.

### Filtering logs
Logs can get quite noisy, so there is an ability to turn log levels on and off using `set_level()`. This will cause the logger to no longer output any log level below the provided argument. For example:

```gml
logger = new Logger();

logger.debug("start");

logger.set_level(Logger.INFO);

logger.debug("hello");
logger.warning("world");
```

In the above example, the log message "start" will be printed. But after setting the log level to `Logger.INFO` (a handy static variable for just "info"), the next debug-level log message "hello" will be silenced, while the warning-level log message "world" will still print as warnings have a higher level than info. The log level order is (from highest to lowest):

- Logger.FATAL
- Logger.ERROR
- Logger.WARNING
- Logger.INFO
- Logger.DEBUG

This is useful in development to quickly turn on and off groups of logs. This means you don't have to remove groups of debug logs just to make the logging quieter, you can adjust the log level instead.

Note: Silencing log levels will also prevent sentry actions from happing at that log level such as setting breadcrumbs or sending reports.

### Logging to file
In the default configuration, the Logger only logs to the output pane (stdout). But it can also log to a file, by using `log_to_file()`

```gml
logger = new Logger().log_to_file()
```

Which is equivelent to:
```gml
logger = new Logger();
logger.log_to_file();
```

Setting this will cause the logger to begin logging all values to file. By default, a filename containing the date and time the program was started will be used, however a custom filename can be provided with `log_to_file("file.log")`. The default directory is the game's savegame directory.

Note: gamemaker does not write log file contents in real-time, and so you may find that no log file is created even on exiting the game! In order to avoid losing log data, you have two options:

1. Turn on "autoflush", using `log_to_file(undefined, true)`, which will cause each log line that is written to be followed by a "flush" operation (actually achieved by closing and re-opening the log file. janky, I know)
2. Periodically call `logger.flush_to_file()` for example in an alarm.

Calling `logger.close_log()` also writes the file, but does not re-open the file for further writing, until you run `log_to_file()` again.

Note: when you spawn new loggers by binding, they will know who their "grandparent" logger is (the original logger that you got by doing `new Logger()`), and will use that logger's file logging function if they don't have their own. You can also give an individual logger their own logfile, but be aware: if you don't use a custom filename, you run the risk of two loggers picking to use the same filename for writing, which may cause unexpected behaviour.

### JSON logging mode
Logger can be put into json logging mode, which will cause all the log messages in the output console and any logfiles to be in json format. This is useful for working with other tools.

```gml
logger = new Logger();
logger.set_global_json();
```

You can turn json mode off again using `logger.set_global_json(false)`.

This does not affect the functionality of the Sentry integration. It will continue to work as normal.