## Getting your Sentry DSN
Before you begin, you first need an account on [Sentry.io](https://sentry.io), where you need to create a new project, and fetch your DSN. The DSN is a unique URL that you will use in your game, for it to be able to post bug reports and logs to your account on Sentry.io.

1. Visit [Sentry.io](https://sentry.io) and log in or sign up
1. If you are a new user, you will be shown a new project wizard. If you are an existing user, click "Create ProjecT" from your projects page
1. You will be asked to "Choose a Platform". you may ignore this section.
1. Sroll down to "Give your project a name" where you can give your project a name and create your project.
1. Upon project completion, you may see a "Configure your application" page, somewhere near the top is a "Get your DSN" link. Click this rather than picking from the list if icons.
1. Copy the DSN.

If you miss the "Copy DSN" button, but successfully created a projet, you can find this DSN in your project settings at `Settings > Projects > [your project name] > Client Keys (DSN)`

## Quickstart
The quickest way to start is to import the `Sentry` folder from the package into your game, and somewhere early on in the game (like a create event, or a global script), add the following code (replacing the string with your DSN from the above section):

```gml
sentry = new Sentry("https://############################(at)#######.sentry.io/#######");
exception_unhandled_handler(sentry.exception_handler);
```

This registers gmlogging-suite as the global exception handler. Any uncaught exceptions will be handled by sentry, and your players will be shown the error and asked whether they want to submit the error to you. That's all you need to do if you want basic error reporting in your game!

## Advanced usage

### Configuration Options
There are several configurable options that can be set using `set_option()`. For example:

```gml
sentry = new Sentry("https://############################(at)#######.sentry.io/#######");

sentry.set_option("ask_to_send", false)
sentry.set_option("breadcrumbs_max", 20)
```

The available options are:
- **breadcrumbs_max** (default 100): Sets the maximum number of breadcrumbs that will be stored. See next section for an explanation of breadcrumbs.
- **backup_before_send** (default true): Causes gmlogging-suite to save an error report to disk, in case the game is unable to send the error report for some reason. This allows the game to retry sending the error report on the next startup.
- **backup_autoclean** (default true): Causes gmlogging-suite to automatically delete saved error reports after successfully sending them to sentry. It is highly recommended that you leave this option on.
- **backup_path** (default ""): Path for where the backup reports will go. Leaving this as an empty string will cause backup reports to go into the usual save file location for the game.
- **show_popup** (default true): Whether to show a popup when handling an error. This option is useful if you are building your own in-game dialogues for allowing users to manage their bug reports. **Note**: setting this option to `false` does not prevent the game from closing when handling an exception.
- **ask_to_send** (default: true): This option overrides the `show_popup` option. Instead of a popup, it shows a Yes/No dialogue containing the error message, asking if the user would like to submit this error. If the user clicks "No", the report will not be sent. **Note**: setting both `ask_to_send` and `show_popup` to `false` may cause reports to fail to send, as the game may close before it has to chance to. You may need to re-send the reports on the next game startup to ensure they are sent.
- **error_message**: This string is used in the error message, and can be customized.
- **show_stacktrace** (default: true): Shows a stacktrace in the popup.
- **separator**: This string is used in the error message as a separator, it is normally a long string of "_______".
- **question**: This string contains the "Would you like to submit this error?" text that is shown at the bottom of the question dialogue. It can be customized.
- **thanks**: This string contains the "Report submitted, thanks!" text that is shown after the report is submitted. It can be customized.
- **newline**: This string contains the newline character used in the messages. It can be customized in case the defaults do not correctly render on some platforms.

### Tags
Tags are additional key:value pairs that can be stored in the sentry instance, that will be sent alongside your error reports. They are useful for storing additional context information about the game, such as game mode, or other game settings.

Tags can be set and removed at any time using:
```gml
sentry.add_tag("game mode", _game_mode);

...
sentry.remove_tag("game mode");
```

### Breadcrumbs
Breadcrumbs are a powerful debugging feature. They are a small amount of data stored temporarily, which will be sent in the event an error occurs. If no error occurs, they are not sent. This is useful for sending contextual information that may be useful in the event of an error, and relies on you consciously adding data to the breadcrumbs at strategic points in your code.

For example:
```gml
sentry.add_breadcrumb("player", "picked up item", {item: _item_id})
```

IN the above example, a breadcrumb of the category "player", has the message "pcked up item", and stores some extra data with it to help with debugging.

This breadcrumb will be stored until it either gets removed because newer breadcrumbs are coming in (how many breadcrumbs will be stored is set by the **breadcrumbs_max** option), or an error happens, causing a report to be sent containing the stored breadcrumbs.

### User
A function is provided for you to record user details for the player, should you choose to record it. This is useful in particular for linking bug reports to specific play-testers. Sentry.io's platform allows you to group and filter repotrs by user. Please be aware of the privacy implications of storing such information.

For example:
```gml
sentry.set_user("id:1234", "user@example.com", "xXx_noob_killer_69_xXx", {tester: true})
```

Not all arguments are required. For example, to use just a username:
```gml
sentry.set_user(undefined, undefined, "username")
```
(Note in newer GMS2 versions you are able to do `sentry.set_user(,,"username")`)

User data can be cleared using `sentry.clear_user()`.

### Sending a report manually
Using `exception_unhandled_handler(sentry.exception_handler);` will cause any exceptions that normally lead to a crash of the game to be handled and a report sent. However there are occasions where you might wish to manually send a report. This can be done using `send_report()`

```gml
sentry.send_report(LEVEL_INFO, "Here is a report")
```

Note: options like the **ask_to_send** also apply here.

### Saved error report backups
Setting option **backup_before_send** to true (the default value), causes error reports to be saved to disk, allowing you to handle them upon next game start up, or build your own UI to allow players to manage it. To automatically just send off all backed up reports, a single function will do it:

```gml
sentry.send_all_backed_up_reports()
```
This will loop through all the backed up reports, and send them. Sentry.io is smart enough to not cause duplicate errors if the same report is sent mulitple times (each report has a unique ID, and will not cause duplicates). Note: this method is not ideal, as a frequently crashing game, or a bad internet connection could cause many reports to be saved, which may cause problems when they all try to submit at the same time.

For finer-grained control over sending reports, and building your own user interface for handling reporting, you can fetch a list of available backup reports:

```gml
file_list = sentry.list_all_backed_up_reports()
```

The returned value is an array containing all the file names that match the backup file name pattern.

You can then op to send one of these files, by providing the file name to `send_backed_up_report()`
```gml
sentry.send_backed_up_report(file_list[0])
```

Or you can opt to delete all backed up reports without taking further action
```gml
sentry.delete_all_backed_up_reports()
```

### Turning Sentry off
Sentry can be turned off by instantiating it with an invalid DSN, for example: `sentry = new Sentry("")`. Sentry will normally show an error to inform you that the DSN was invalid (a way to ensure you don't accidentally ship the game with a bad DSN), however this error message can be surpressed by setting the macro `SENTRY_WARN_WHEN_NO_DSN` in the `Sentry/_sentry_macros` resource to `false`. Doing this will cause no error to show up when DSN is invalid.

This allows Sentry to be used without it sending reports to Sentry.io. It will carry out all of its other behaviours, including saving error logs to file, and showing popups to ask whether a user wants to send the report, but will simply not run the code that actually does the sending. This is useful to turn off Sentry during development, where a large volume of errors would be expected.

Don't forget to turn it back on for release!
 