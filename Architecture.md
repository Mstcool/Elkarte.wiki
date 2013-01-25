# Architecture
### Execution flow
Execution flow is mainly this:

 index.php -> Dispatcher.class -> forwards to the right action handler: a controller-function/method.

 -> the action handler may be a menu-based handler or directly an action handler

 -> the menus will forward to the appropriate controller-function/method according to selection.

 -> the controller function/method uses helpers (i.e. list_xxx()), .subs utilities, and passes control to the template.

### Roles

* Controllers
 * sources/controllers and sources/admin (for admin area)
 * they contain the action handlers, the functions/methods with naming pattern: action_xxx()
 * makes permission checks, data sanitization and validation, processing, initializes contextual data and templates
* Utilities, helpers, database work
 * sources/subs, mainly. Also list_xxx() functions, helpers in controller files, classes in /subs.
 * should be the only level which contains queries.
 * should only use the widely available globals, i.e. $modSettings, $user_info (avoided if possible though), $smcFunc, $sourcedir, $librarydir.
 * only a few specialized functions should use $context: those which are dedicated to be controller helpers, with the only role to fill $context. (i.e. prepareContextXxx())
* Templates
 * use $context, the contextual data, to fill and present the output.
 * should not contain or do almost anything else. (i.e. no queries, no superglobals, only a few globals)
