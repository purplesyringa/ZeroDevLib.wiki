*ZeroPage* **constructor**(*[[ZeroFrame]]* frame)

> Creates a new **ZeroPage** instance from [[ZeroFrame]] object.


# Main functionality

*Promise* **cmd**(*String* cmd, params)

> Wraps **ZeroFrame**.cmd with a promise. **Always resolves, unlike ZeroFrame.cmdp which rejects in case the result contains `error` property.**

*Promise\<String>* **sign**(*String* file=`"content.json"`)

> Signs the file you passed. If the signing was correct, returns `file`. If something went wrong, the error object is rejected.

*Promise\<String>* **publish**(*String* file=`"content.json"`)

> Signs and publishes the file you passed. If both signing and publishing were correct, returns `file`. If something went wrong, the error object is rejected.

*Promise\<Object>* **getSiteInfo**()

> Same as `cmd("siteInfo")`.

*Promise\<String>* **getUser**()

> Returns `auth_address` of current user. Same as `cmd("siteInfo").auth_address`.

*Promise\<Boolean>* **isSignable**(*String* file)

> Returns whether current user can sign the file. Always returns `true` for site owner, otherwise checks *fileRules*.


# Events

**on**(*String* cmd, callback(*Object{cmd, id, params}* message))

> Registers an event listener. When UiWebsocket emits `cmd` event (e.g. `setSiteInfo` or `peerReceive`), `callback` is called.

**once**(*String* cmd, callback(*Object{cmd, id, params}* message))

> Registers an event listener (like **on**). The callback is emitted only for the first issued event.

**off**(*String* cmd, callback(*Object{cmd, id, params}* message))

> Unregisters event listener registered by **on** or **once**.

**emit**(*String* cmd, *Object* arg)

> Calls event listeners for `cmd` event.


# Alerts

*Promise\<String>* **prompt**(*String* message, *String* type=`"text"`)

> Asks the user to input something. `type` can be `"text"` (default) or `"password"`. Returns the value.

**alert**(*String* message)

> Alerts a message via *info* notification.

*Promise\<Number>* **confirm**(*String* message, *String* button=`"ok"`)

> Asks the user to confirm the action. Returns in case user clicks the button, doesn't resolve in case the user dismisses the notification.

*Progress* **progress**(...)

> Shows a progress-notification with the arguments passed, like in **log** method.
> 
> Returns a *Progress* object, with the following methods:
> 
> - **setPercent**(*Number* percent)
> 
> Sets the progress state. **Passing *0* sets the progress bar to 0% (unlike standard implementation, which shows infinite progress instead).**
> 
> - **setMessage**(*String* message)
> 
> Changes progress message.
> 
> - **done**()
> 
> Marks the progress notification as done, thus closing it.


# Utility methods

**log**(...) / **warn**(...) / **error**(...)

> Shows an *info*/*error* notification, logging all the arguments you pass like this:
> 
> - `string` -> `string`
> - `number` -> `number.toString()`
> - `undefined` -> `"undefined"`
> - `null` -> `"null"`
> - `object` -> `JSON.stringify(object)`
> - `true` -> `"true"`
> - `false` -> `"false"`
> - `func` -> `func.toString()`
> - otherwise `"unknown"`

*Boolean* **isFunctionCalledInside**(*Function* search)

> Returns whether `search` is present in current call stack.