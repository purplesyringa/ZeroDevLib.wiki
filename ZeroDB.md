*ZeroDB* **constructor**(*[[ZeroPage]]* page)

> Creates a new **ZeroDB** instance from [[ZeroPage]] object.


# Simple queries

*Promise\<Array>* **query**(*String* query, *Object* placeholders=`{}`)

> Returns the result of the query specified by `query`.
>
> ```javascript
> const posts = await zeroDB.query("SELECT * FROM posts");
> for(const post of posts) {
>     console.log("Post:", post.title);
> }
> ```

*Promise\<Object>* **insertRow**(*String* dataFile, *String* contentFile, *String* table, *Object* row, *Object{source, column}* autoIncrement=`null`, *String* privatekey=`null`)

> Reads `dataFile` file as JSON object (let's call it `data`). Adds `row` element to `data[table]` array, like `data[table].push(row)`. Then the file is written, signed and published (with `privatekey` specifing with what key to sign. The default `null` value means "guess").
>
> If the `autoIncrement` object is passed, it's used like this:
> ```javascript
> row[autoIncrement.column] = data[autoIncrement.source]++;
> ```
> If `autoIncrement.source` property doesn't exist (e.g. `data` is empty or the file doesn't exist at all), it's used as zero.
>
> The return value is `row`, with the auto-incremented column included.
>
> ```javascript
> await zeroDB.insertRow(
>     `data/users/${address}/data.json`,
>     `data/users/${address}/content.json`,
>     "posts",
>     {title, body},
>     {column: "id", source: "next_post_id"}
> );
> ```

*Promise* **changeRow**(*String* dataFile, *String* contentFile, *String* table, *Object* f(*Object* row), *String* privatekey=`null`)

> Reads `dataFile` file as JSON object, and filters its `table` property (treating it as array) with `f` function. The function is passed the row. The returned value is saved to the file. The file is signed, published, etc., just like in **insertRow**.
>
> ```javascript
> await zeroDB.changeRow(
>     `data/users/${address}/data.json`,
>     `data/users/${address}/content.json`,
>     "posts",
>     row => row.id === newRow.id ? newRow : row
> );
> ```

*Promise* **removeRow**(*String* dataFile, *String* contentFile, *String* table, *Boolean* f(*Object* row), *String* privatekey=`null`)

> Reads `dataFile` file as JSON object, and filters its `table` property (treating it as array) with `f` function. The function is passed the row. If the returned value is `true`, the row is removed. If it's `false`, the row is skipped. The file is signed, published, etc., just like in **insertRow**.
>
> ```javascript
> await zeroDB.removeRow(
>     `data/users/${address}/data.json`,
>     `data/users/${address}/content.json`,
>     "posts",
>     row => row.id === deleteRowId
> );
> ```


# Other

*Promise* **changePair**(*String* dataFile, *String* contentFile, *String* key, *Object* value, *String* privatekey=`null`)

> Reads `dataFile` as JSON object (let's call it `data`). Sets its `key` property to `value`, like `data[key] = value`. The file is signed, published, etc., just like in **insertRow**.
>
> ```javascript
> await zeroDB.changePair(
>     `data/users/${address}/data.json`,
>     `data/users/${address}/content.json`,
>     "hub",
>     newUserHub
> );
> ```

*Promise\<Number>* **getJsonID**(*String* path, *Number* version)

> Checks `json` table for the ID for file `path`. The `version` property should match the version in `dbschema.json`. `path` must be relative to `dirname(db_path)`.
>
> For example, if the database is in `data/mydb.db`, and the file you're going to check is `data/users/.../content.json`, and you're using `"version": 2` in `dbschema.json`, call it like this:
> ```javascript
> getJsonID("users/.../content.json", 2)
> ```
>
> ```javascript
> const userJsonID = await zeroDB.getJsonID(`users/${address}/content.json`, 2);
> ```