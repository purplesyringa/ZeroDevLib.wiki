*ZeroPage* **constructor**(*[[ZeroFrame]]* frame)

> Creates a new **ZeroPage** instance from [[ZeroFrame]] object.


# Main functionality

*Promise* **cmd**(*String* cmd, params)

> Wraps **ZeroFrame**.cmd with a promise. **Always resolves, unlike ZeroFrame.cmdp which rejects in case the result contains `error` property.**
>
> ```javascript
> console.log(await zeroPage.cmd("serverInfo")); `{ip_external: true, ...}`
> ```

*Promise\<String>* **sign**(*String* file=`"content.json"`)

> Signs the file you passed. If the signing was correct, returns `file`. If something went wrong, the error object is rejected.
>
> ```javascript
> try {
>     await zeroPage.sign("data/users/" + address + "/content.json");
>     console.log("Success");
> } catch(e) {
>     console.log("Error", e);
> }
> ```

*Promise\<String>* **publish**(*String* file=`"content.json"`)

> Signs and publishes the file you passed. If both signing and publishing were correct, returns `file`. If something went wrong, the error object is rejected.
>
> ```javascript
> try {
>     await zeroPage.publish("data/users/content.json");
>     console.log("User permissions updated");
> } catch(e) {
>     console.log("Error", e);
> }
> ```

*Promise\<Object>* **getSiteInfo**()

> Same as `cmd("siteInfo")`.
>
> ```javascript
> const siteAddress = (await zeroPage.getSiteInfo()).address;
> ```

*Promise\<String>* **getUser**()

> Returns `auth_address` of current user. Same as `cmd("siteInfo").auth_address`.
>
> ```javascript
> const currentUser = (await zeroPage.getSiteInfo()).auth_address;
> ```

*Promise\<Boolean>* **isSignable**(*String* file)

> Returns whether current user can sign the file. Always returns `true` for site owner, otherwise checks *fileRules*.
>
> ```javascript
> if(await zeroPage.isSignable("data/users/" + authAddress + "/content.json")) {
>     showEditButton();
> }
> ```


# Events

**on**(*String* cmd, callback(*Object{cmd, id, params}* message))

> Registers an event listener. When UiWebsocket emits `cmd` event (e.g. `setSiteInfo` or `peerReceive`), `callback` is called.
>
> ```javascript
> zeroPage.on("setSiteInfo", ({params: siteInfo}) => {
>     if(siteInfo.event) {
>         console.log("Event:", siteInfo.event);
>     }
> });
> ```

**once**(*String* cmd, callback(*Object{cmd, id, params}* message))

> Registers an event listener (like **on**). The callback is emitted only for the first issued event.

**off**(*String* cmd, callback(*Object{cmd, id, params}* message))

> Unregisters event listener registered by **on** or **once**.

**emit**(*String* cmd, *Object* arg)

> Calls event listeners for `cmd` event.


# Alerts

*Promise\<String>* **prompt**(*String* message, *String* type=`"text"`)

> Asks the user to input something. `type` can be `"text"` (default) or `"password"`. Returns the value.
>
> ```javascript
> const name = await zeroPage.prompt("Enter your name:");
> ```

**alert**(*String* message)

> Alerts a message via *info* notification.
>
> ```javascript
> zeroPage.alert("Hello, world!");
> ```

*Promise\<Number>* **confirm**(*String* message, *String* button=`"ok"`)

> Asks the user to confirm the action. Returns in case user clicks the button, doesn't resolve in case the user dismisses the notification.
>
> ```javascript
> if(await zeroPage.confirm("Do you want to delete this post?", "Delete")) {
>     deletePost();
> }
> ```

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
>
> ```javascript
> const p = zeroPage.progress("Doing stuff...");
> await doStuff1();
> p.setPercent(25);
> await doStuff2();
> p.setPercent(50);
> p.setMessage("Doing other stuff...");
> await doOtherStuff();
> p.setMessage("Done.");
> p.done();
> ```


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
>
> ```javascript
> zeroPage.log("undefined =", undefined);
> ```

*Boolean* **isFunctionCalledInside**(*Function* search)

> Returns whether `search` is present in current call stack.
>
> ```javascript
> function Transaction(f) {
>     const id = Math.random().toString(36).substr(2);
>     _startTransaction(id);
>     f();
>     _endTransaction(id);
> }
> function Commit() {
>     if(!zeroPage.isFunctionCalledInside(Transaction)) {
>         throw new Error("Commit is called outside transaction");
>     }
>     _commitCurrentTransaction();
> }
> function Insert(row) {
>     if(zeroPage.isFunctionCalledInside(Transaction)) {
>         _queueTransactionInsert(row);
>     } else {
>         // Simulate transaction
>         const id = Math.random().toString(36).substr(2);
>         _startTransaction(id);
>         _queueTransactionInsert(row);
>         _commitCurrentTransaction();
>         _endTransaction(id);
>     }
> }
>
> Insert(1); // inserts right now
> Transaction(() => {
>     Insert(2);
>     Insert(3);
>     Insert(4);
>     Commit(); // inserts 3 rows at once
> });
> ```