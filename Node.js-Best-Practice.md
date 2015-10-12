### Validate that Callbacks are Callable

As stated before Node.js uses a lot of callbacks. Node.js is also weakly typed. The compiler allows any variable to be converted to any other data type. This lack of typing can cause one big problem.

Only functions are callable.

This means that if you pass a string to a function that needed a callback function your application will crash when it tries to execute that string.

This is obviously bad, but upon first blush there is no simple way to solve it. You could wrap the execution of all callbacks in try catch statements, or you could use if statements to determine if a callback has been passed in.

However, there is a simple way of validating that callbacks are callable which requires only one line of code, and it accounts for optional callbacks as well as checking data type.

```javascript
callback = (typeof callback === 'function') ? callback : function() {};
```

This determines if the callback is a function. If it’s not a function for any reason it creates an empty function and sets the callback to be that function. This way all callbacks are callable and optional.

Place that line at the top of each function that receives a callback and you will never crash due to uncallable callbacks again.


### Use Exception Handling When Errors Can Be Thrown

Most methods in Node.js will follow the “error first” convention, but some functions don’t. These functions are not Node.js specific function, they instead come from JavaScript. There are lots of functions that can cause exceptions. One of these functions is JSON.parse which throws an error if it can’t parse a string into JSON.

How do we detect this error without crashing our server?

This is a perfect time to use a classic JavaScript try catch.

```javascript
var parsedJSON;
 
try {
    parsedJSON = JSON.parse('some invalid JSON');
} catch (err) {
    // do something with your error
}
 
if (parsedJSON) {
    // use parsedJSON
}
```

You can now be sure that the JSON was parsed correctly before using it.

This can be even more useful when using it in modules.

```javascript
function parseJSON(stringToParse, callback) {
 
    callback = (typeof callback === 'function') ? callback : function() {};
 
    try {
 
        var parsedJSON = JSON.parse(stringToParse);
 
        callback(null, parsedJSON);
 
    } catch (err) {
 
        callback(err, null);
 
        return;
 
    }
 
 
}
```
Of course the above example is slightly contrived, however, the idea of using try catch is a very good practice.
