*ZeroAuth* **constructor**(*[[ZeroPage]]* page, *String[]* acceptedDomains=`["zeroid.bit"]`)

> Creates a new **ZeroAuth** instance from [[ZeroPage]] object.
>
> ```javascript
> const zeroAuth = new ZeroAuth(zeroPage, ["zeroid.bit", "kxoid.bit"]);
> ```


# Authentication

*Object{user, address}|null* **getAuth**()

> Returns current authentication information. `user` is `cert_user_id`, `address` is `auth_address`. This function shouldn't be called on page load, since the info is probably not loaded yet. This function is recommended to be called only after **requestAuth**.

*Promise<Object{user, address}|null>* **getAuthAsync**()

> Same as **getAuth**, but always returns the current state.
>
> ```javascript
> if(!await zeroAuth.getAuthAsync()) {
>     showLoginDialog();
> }
> ```

*Promise<Object{user, address}|null>* **requestAuth**()

> Asks the user to login via the providers specified in **acceptedDomains** (those are specified during the creation of the **ZeroAuth** object). If the user accepts, the new state is returned. If the user declines the request (i.e. by selecting `No certificate`), `String("User rejected to authorizate")` is rejected.
>
> ```javascript
> const auth = await zeroAuth.requestAuth();
> console.log("You are:", auth.user);
> ```


# Utility

*Boolean* **isValidAddress**(*String* address)

> Returns whether the `cert_user_id` is correct -- i.e. it contains exactly one `@` sign.
>
> ```javascript
> if(!zeroAuth.isValidAddress(id)) {
>     zeroPage.error("Looks like you've entered a wrong user ID.");
> }
> ```


# Deprecated

*Object{user, address}|null* **activeAuth** *(property)*

> Contains current authentication information. `user` is `cert_user_id`, `address` is `auth_address`.

*String* **addressToFilename**(*String* address)

> Transforms `a@b` into `[a]b`.