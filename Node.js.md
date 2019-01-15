Node js is asynchronous event driven Javascript runtime. (https://nodejs.org/en/about/)

### Best open source code-bases for inspiration:
***

* https://github.com/TryGhost/Ghost/tree/master/core/server (Great example of how to make a big app)
* https://github.com/pencilblue/pencilblue (Not modern Node, but very clean and well documented)
* https://github.com/coderaiser/cloudcmd/tree/master/server (Really nice code, not 100% modern, but sharp none the less

### Must know basic-concepts before diving deep into the Node:

***

* Javascript basics (https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics)
* Closures, Higher-order functions and functional programming paradigm ( https://hackernoon.com/effective-functional-javascript-first-class-and-higher-order-functions-713fde8df50a)
* Event loop (https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/)
* Promise Chains (https://developer.ibm.com/node/2016/08/24/promises-in-node-js-an-alternative-to-callbacks/)
* Async-Await if using newer versions of Node.js (https://blog.risingstack.com/mastering-async-await-in-nodejs/)
* REPL (https://flaviocopes.com/node-repl/)


### Best practices

***

* Use ESlint/XO - ESLint is the de-facto standard for checking possible code errors and fixing code style, not only to identify nitty-gritty spacing issues but also to detect serious code anti-patterns like developers throwing errors without classification. Though ESLint can automatically fix code styles, other tools like **prettier** and **beautify** are more powerful in formatting the fix and work in conjunction with ESLint. XO is abstraction built on top of ESlint that allows you to lint your code without making config files.
* Put curly braces on the same line - https://stackoverflow.com/questions/3641519/why-do-results-vary-based-on-curly-brace-placement
* Name all functions, including closures and callbacks. Avoid anonymous functions. This is especially useful when profiling a node app. Naming all functions will allow you to easily understand what you're looking at when checking a memory snapshot
* Use lowerCamelCase when naming constants, variables, and functions and UpperCamelCase (capital first letter as well) when naming classes. This will help you to easily distinguish between plain variables/functions, and classes that require instantiation. Use descriptive names, but try to keep them short
* Prefer 
```js 
const 
``` 
to
``` js
let
```
Avoid 
```js
var
```
at all costs.
* Require modules at the beginning of each file, before and outside of any functions. This simple best practice will not only help you easily and quickly tell the dependencies of a file right at the top but also avoids a couple of potential problems
* When developing a module/library in a folder, place an index.js file that exposes the module's internals so every consumer will pass through it. This serves as an 'interface' to your module and eases future changes without breaking the contract
* Prefer the strict equality operator === over the weaker abstract equality operator ==. == will compare two variables after converting them to a common type. There is no type conversion in ===, and both variables must be of the same type to be equal
* Node 8 LTS now has full support for Async-await. This is a new way of dealing with asynchronous code which supersedes callbacks and promises. Async-await is non-blocking, and it makes asynchronous code look synchronous.
*  Partition your code into components, each gets its own folder or a dedicated codebase, and ensure that each unit is kept small and simple. Read for more https://github.com/i0natan/nodebestpractices/blob/master/sections/projectstructre/breakintcomponents.md


### Common pitfalls

***
**Blocking the event loop**

JavaScript in Node.js (just like in the browser) provides a single threaded environment. This means that no two parts of your application run in parallel; instead, concurrency is achieved through the handling of I/O bound operations asynchronously. For example, a request from Node.js to the database engine to fetch some document is what allows Node.js to focus on some other part of the application:

```js
// Trying to fetch a user object from the database. Node.js is free to run other parts of the code from the moment this function is invoked...
db.User.get(userId, function(err, user) {
	// .. until the moment the user object has been retrieved here
})
```

However, a piece of CPU-bound code in a Node.js instance with thousands of clients connected is all it takes to block the event loop, making all the clients wait. CPU-bound codes include attempting to sort a large array, running an extremely long loop, and so on.
The fundamental idea is to not do CPU intensive work within the front facing Node.js instances - the ones clients connect to concurrently.

**Invoking a Callback More Than Once**

 Callbacks used to be the only way asynchronous elements of your code communicated with each other - up until promises were introduced. Callbacks are still in use, and package developers still design their APIs around callbacks. One common Node.js issue related to using callbacks is calling them more than once. Typically, a function provided by a package to do something asynchronously is designed to expect a function as its last argument, which is called when the asynchronous task has been completed:
```js
module.exports.verifyPassword = function(user, password, done) {
	if(typeof password !== ‘string’) {
		done(new Error(‘password should be a string’))
		return
	}

	computeHash(password, user.passwordHashOpts, function(err, hash) {
		if(err) {
			done(err)
			return
		}
		done(null, hash === user.passwordHash)
	})
}
```

Notice how there is a return statement every time “done” is called, up until the very last time. This is because calling the callback doesn’t automatically end the execution of the current function. If the first “return” was commented out, passing a non-string password to this function will still result in “computeHash” being called. Depending on how “computeHash” deals with such a scenario, “done” may be called multiple times. Anyone using this function from elsewhere may be caught completely off guard when the callback they pass is invoked multiple times.

Being careful is all it takes to avoid this Node.js error. Some Node.js developers adopt a habit of adding a return keyword before every callback invocation:

```js
if(err) {
	return done(err)
}
```
In many asynchronous functions, the return value has almost no significance, so this approach often makes it easy to avoid such a problem.

**Deeply Nesting Callbacks**

Deeply-nesting callbacks often referred to as “callback hell”, is not a Node.js issue in itself. However, this can cause problems making code quickly spin out of control.
By nesting callbacks, we easily end up with error-prone, hard to read, and hard to maintain code. One workaround is to declare these tasks as small functions, and then link them up. Although, one of the (arguably) cleanest solutions to this is to use a utility Node.js package that deals with asynchronous JavaScript patterns, such as Async.js

**Expecting callbacks to Run Synchronously**

Asynchronous programming with callbacks may not be something unique to JavaScript and Node.js, but they are responsible for its popularity. With other programming languages, we are accustomed to the predictable order of execution where two statements will execute one after another unless there is a specific instruction to jump between statements. Even then, these are often limited to conditional statements, loop statements, and function invocations.

However, in JavaScript, with callbacks a particular function may not run well until the task it is waiting on is finished.
**Anything that needs to happen after a callback has fired needs to be invoked from within it.**

**Assigning to exports instead of module.exports**

Node.js treats each file as a small isolated module. If your package has two files, perhaps “a.js” and “b.js”, then for “b.js” to access “a.js”’s functionality, “a.js” must export it by adding properties to the exports object:
```js 
//a.js
exports.verifyPassword = function(user, password, done) { ... }
```
When this is done, anyone requiring “a.js” will be given an object with the property function “verifyPassword”.
However, what if we want to export this function directly, and not as the property of some object? We can overwrite exports to do this, but we must not treat it as a global variable then:
```js
// a.js
module.exports = function(user, password, done) { ... }
```
Notice how we are treating “exports” as a property of the module object. The distinction here between “module.exports” and “exports” is very important, and is often a cause of frustration among new Node.js developers.

**Throwing Errors from Inside Callbacks**

JavaScript has the notion of exceptions.JavaScript can “throw” and catch exceptions in try-catch blocks.
However, try-catch will not behave as you might expect it to in asynchronous situations. For example, if you wanted to protect a large chunk of code with lots of asynchronous activity with one big try-catch block, it wouldn’t necessarily work.
```js
try {
	db.User.get(userId, function(err, user) {
		if(err) {
			throw err
		}
		// ...
		usernameSlug = slugifyUsername(user.username)
		// ...
	})
} catch(e) {
	console.log(‘Oh no!’)
}
```
If the callback to “db.User.get” fired asynchronously, the scope containing the try-catch block would have long gone out of context for it to still be able to catch those errors thrown from inside the callback.
This is how errors are handled in a different way in Node.js, and that makes it essential to follow the (err, …) pattern on all callback function arguments - the first argument of all callbacks is expected to be an error if one happens.







