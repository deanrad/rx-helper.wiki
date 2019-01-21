_To see a specific example, check out the [Days Without Accident](https://github.com/deanius/rx-helper/wiki/Case-Study:-Days-Without-Accident) Case Study in the wiki._

# Rx Helper - What is it?

A library to help you use the power of RxJS to:

- Modularize your apps, building out from a core of framework-independent logic
- Stub out unknowns so you can get right to work on the essence of your application
- Have a [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) that allows you to swap out UI frameworks, persistence tiers, or _any other component_ while leaving most of your program unchanged.

Like JQuery enabled a boom in productivity by paving over differences between browsers, Rx-Helper allows you to pave over differences between:

- Client/server programming style
- One UI framework and another
- Data that's available now, and data that's available later

This last point is very powerful - and if you've already hit up against the many limitations of `async`/`await` and Promises, this can help you stay clear of them.

# Solutions to Your Problems

## Weaknesses of Promises

### What is the central problem that these JavaScript tools are aiming to solve?

- Promises
- Observables
- Generators
- `async`/`await`

It is that that the instructions you write have to wait until they have the data to do their work. And like the late great Tom Petty said, "The Waiting Is The Hardest Part"

Waiting, in code, necessitates that you jump through various hoops to bring the instructions (which exist in the here-and-now) and data (which exist in the future, once the API call returns, or the user clicks) into the same place. Or does it? If you're aware of the Problems of Promises - that they are not cancellable, lazy, or useful for streams of events, or the problems of `async/await` - that can allow network responses to crash your entire process, or that it can make your code very highly unparallelized if used in a loop, you'll welcome the changes you'll see shortly. 

## An apps' inputs and outputs are lost in a sea of framework details

Consider command line programs like `grep` where you basically consider the `stdout` to be a function of `stdin` and that's that. It's easy to know what the inputs and outputs of a program like that are.

Contrast that to a modern day NodeJS app. Where is the `stdin`? No single variable represents _"The stream of HTTP requests coming in to the system"_ They're obscured somewhere inside a callback handed to `app.use`.

Consider front-end apps, similarly lacking in clarity as to what the inputs and outputs are. The inputs to your current DOM state might be a mixed bag of **route navigations**, **user click**s, and **API response**s. And the outputs include **DOM state**, **Analytics logging POSTs**, and **API calls** the app has put out on the wire.

When a user reports your app not working, it's very challenging to find and assess these inputs in order to troubleshoot.

## Hard. Testing Async Is

> We can test our asynchronous RxJS code synchronously and deterministically by virtualizing time using the TestScheduler.

This quote, from the RxJS [Marble Testing Wiki](https://github.com/ReactiveX/rxjs/blob/master/doc/marble-testing.md), should make a little 💡 go off in your head.

> If time is represented by just a number, why couldn't we run tests instantaneously, if the correct timestamps are on the data points?

Okay, maybe you didn't think *exactly* that, but you could have. Because computers can work with arrays of numbers nearly as easily as individual numbers, if time operations, like delaying something a second into the future could be simulated by a (possibly random) increment of a timestamp from, say `10,000,000` to `10,001,000`.

# Solutions

## Solution 1: Use Observables

Observables are like the plural version of a Promise. By letting you deal with **Values Over Time**, they can allow your programs to shed complexity here and now — today.

Do you think it's possible to write a Download Manager, which can run in parallel, or queued mode via a simple toggle, without a single Promise or `async`/`await`? It is! [See if you like its style here.](http://www.deanius.com/rx-helper-downloads.html)

Observables are available in libraries like [RxJS](https://rxjs.dev/) and [zen-observable](https://github.com/zenparsing/zen-observable) today, and they are in [a TC-39 proposal](https://github.com/tc39/proposal-observable) to be included in the JavaScript language. The situation is much like Promises were in a few years ago, when you had your choice of libraries like [Q](https://github.com/kriskowal/q) and [Bluebird](http://bluebirdjs.com/docs/getting-started.html).

Observables allow one **or many** events to be grouped together in a single variable, in a way that is highly enabling of

- HTTP streaming and WebSockets
- Realtime server-to-client communication
- Efficient shutdown/cancellation of in-progress computation
- Coordination and control of data-producing processes

In short, they fit the bill for many client and server needs, and soon it'll be as unthinkable that you would juggle multiple promises as it is that you would do memory-address Math to index into an array!

## Solution 2: Combine Streams of Named Events

In a typical front-end app that combines **route navigations**, **user click**s, and **API response**s, such a log may look like the following:

```
  routeNav: path: "/sale"
  sendAnalyticsEvent: path: "/sale"
  userClick: itemID: 369
  addToCart: userId: 245, itemId: 369, quantity: 1
  sendAnalyticsEvent: name: addToCart, userId: 245, itemID: 369
  server/addToCartError: userId: 245, itemId: 369, result: "Out Of Stock"
```

What matters is not exactly _how_ these events are created - but simply that they are created somewhere, and added to a single stream of events that comprise the record of what **has happened**, called the **Action Stream**. Once you have processes that can respond to this record of events (the "Action Stream"), your app can really rock!

What makes this log so easy to follow is that each item is of a labeled type (`dailyReport`, or `accident`), with fields that follow which make sense for that type—only `accident`s) have severity. Now if these were formatted as Flux Standard Actions, you'd be able to make sense of a stream of these things. You could visualize them directly on the client with ReduxDevTools, if you had Redux, and in fact that is a great model to follow. But you would not require Redux to structure your application this way.

As a reminder, [Flux Standard Action](https://github.com/redux-utilities/flux-standard-action)s look like:

```
 {type: "addToCart", payload: {userId: 245, itemId: 369, quantity: 1}}
```

And if you were sending analytics events for event types `routeNav`, and `addToCart`, but no more than one at a time, so the browser does not run out of concurrent HTTP connections, then adding an 'event listener' on the Action Stream could let you do that like the following:

```js
on(/routeNav|addToCart/, ({ action }) => {
  return ajax.post('http://analytics', action.payload);
}, {concurrency: 'serial'})
```

## Solution 3 - Marble Testing

While I don't yet have examples in this repo, using Observables, particularly the RxJS implementation, gives you a testing story that can structure your tests as assertions-over-time. The following tests the `throttleTime` function - whose behavior is to rate-limit a stream. The test runs *synchronously*, without the need to inject mocks, because it runs in the RxJS universe where time is abstracted away to just numbers.

```js
import { scheduler } from 'testing';

it('drop events when applying a throttle to a stream', () => {
  scheduler.run(helpers => {
    const { cold, expectObservable, expectSubscriptions } = helpers;
    const e1 =  cold('-a--b--c---|');
    const subs =     '^----------!';
    const expected = '-a-----c---|';

    const throttled = e1.pipe(
        throttleTime(3, scheduler)
    )

    expectObservable(throttled).toBe(expected);
    expectSubscriptions(e1.subscriptions).toBe(subs);
  });
});
```

Because your inputs to a test can be inputs-over-time, and asserted outputs be values-over-time, you can test things like the growth of a bank account over time as interest compounds. One expected Observable of deposits should yield (literally!) one expected Observable of balances. The tested code is a reducer which adds deposits to the balance, and a daily interest-posting creditor. But all the testing code cares about is that Schedule A of deposits yields Schedule B of balances. That's the power of abstraction.

Ben Lesh says the RxJS test suite runs *2500 asynchronous tests!* in under a second (emphasis mine). If you are already testing your code with such speedy results - without juggling dozens of mocks - then you don't need to consider looking at writing and testing functions of Observables. But in my opinion, once that kind of stuff is figured out for you, it's good to have it on your technological radar.

# For More:

To see a more specific example, check out the [Days Without Accident](https://github.com/deanius/rx-helper/wiki/Case-Study:-Days-Without-Accident) Case Study in the wiki.