**Edit:** _The [REPL](https://repl.it/@deanius/RxHelperCrushesCallbacks) for this article is up at repl.it_

# Simplifying chains of async callbacks with Rx-Helper

## Enough Callbacks Already!
A colleague of mine, who was getting started with some really cool JavaScript stuff in an AWS Lambda function found how gross chains of callbacks can become. But, not to be stopped, he continued putting stuff together, using the `async` npm library, custom synchronous functions that he was forced to do in callback style to satisfy `async`, and by the time I suggested Promises and `utils/promisify` there were 3 types of async code in one short lambda function!

Then console.log debugging came into play, and the typical smattering of `console.log` throughout occurred (you do remember to remove those, or have a linting rule reminding you to do so, right?).

# The task
At a high-level, and good enough for us to understand, the basic essence of the issue was to read lines from a log file, look for interesting ones, and log those interesting ones to a new file.

# Rx Helper and a Model of Your App
Rx Helper guides you toward modeling your application into named events, connected by a field called `type`, triggered upon matches of that field, and returning RxJS Observables. Our Event Model could be:

* `load` - we must load a file of some name, to split it into lines
* `logLines` - we will be provided our lines in an action of type `logLines`
* `goodLines` - the interesting lines will come in an action of type `goodLines`

Also, we want our app to *do* stuff, so in addition to our Event Model, we have a Consequence Model, explaining what "side-effects" are triggered upon our event.

* `load` - When we see `load`, we should open the filename in our `payload`, and read it through, to create a `logLines` action.
* `logLines` - No side-effects. A sync handler will return an event of type `goodLines` containing the "interesting" lines in its payload.
* `goodLines` - When we see `goodLines`, we should write a file (name ending in `.out`)


## See it in Action
![Animation](http://www.deanius.com/RxHelperCrushesCallbacks.gif)

## Rx-Helper and CrossCutting Concerns
Remember we often need to add `console.log` statements throughout the code?

Once we've broken our app down into events, each event processed through the agent, we can add logging for every event in the single line:

```js
agent.addFilter(({ action }) => console.log(JSON.stringify(action)))
```

And conveniently, we can turn all the logging off in one place too, or make it dependent on an environment variable in a single place too. Cool!

## Rx-Helper Fixes Callback Hell

The code shows two ways:



