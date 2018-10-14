*RemoteZeroDB* **constructor**(*[[ZeroPage]]* page, *String* address)

> Creates a new **RemoteZeroDB** instance from [[ZeroPage]] object.
>
> The **RemoteZeroDB** object gives you access to database of `address` site via CORS. The methods work the same way as in [[ZeroDB]].


# Database methods

*Promise\<Array>* **query**(*String* query, *Object* placeholders=`{}`)

*Promise\<Number>* **getJsonID**(*String* path, *Number* version)

> Work the same way as their analogues in [[ZeroDB]].


# Stubs

*Promise* **insertRow**(*String* dataFile, *String* contentFile, *String* table, *Object* row, *Object{source, column}* autoIncrement=`null`, *String* privatekey=`null`)

*Promise* **changeRow**(*String* dataFile, *String* contentFile, *String* table, *Object* f(*Object* row), *String* privatekey=`null`)

*Promise* **removeRow**(*String* dataFile, *String* contentFile, *String* table, *Boolean* f(*Object* row), *String* privatekey=`null`)

> Reject `String("Remote DB cannot be changed")`.