# Case Study - Days Without Accident

Consider the following stream of events, which I would guess would be intelligible to the average developer:

```
  dailyReport: date: 2019-01-01, daysWithoutAccident: 270
  dailyReport: date: 2019-01-02, daysWithoutAccident: 271
  accident: date: 2019-01-03, severity: 7
  dailyReport: date: 2019-01-03, daysWithoutAccident: 0
  dailyReport: date: 2019-01-04, daysWithoutAccident: 1
```

You can read it as the sum (aka `merge`) of two streams:

- A stream of daily Reports, which continue to count days without accidents
- A stream of accidents, which may or may not occur on a given day.

## The Agent

When you use Rx-Helper, you get a helping agent, which you tell to do work for you
in one of a couple of ways. The first, is to tell it to process a Flux Standard Action. Let's process an FSA of type `start`, which we can use to trigger other behavior.

```js
import { Agent } from 'rx-helper'
const agent = new Agent()

agent.process({ type: 'start' })
```

Actions given to `process` become part of the Action Stream, as well as consequential actions, as we'll see shortly.

## Events Over Time

Lets say that an accident happens at midday, with probability 1 in 100.

We'll define a process that — upon startup — randomly causes an `accident` event to be added to the Action Stream. This is using the `rx-compat` syntax for clarity, combined with the `on` method from the `rx-helper` library, which combine to produce the cleanest-possible Rx code.

```js
agent.on('start', () => {
    return interval(1000*60*60*24)           // Every day
       .delay(1000*60*60*12).                // at midday
       .filter(() => Math.random() < 0.01)   // if we're unlucky
       .map(() => ({                         // create the accident info
           date: new Date()
           severity: Math.random().toString(7)[2]
       }))
}, {type: 'accident'})           // And add it to the Action Stream as type: 'accident'
```

There's no wasted code, setTimeout, `async/await` or even local variables! Let's dig in..

The first argument to `on` is the trigger for when the function will be run. We already added an event to the Action Stream that will ensure this function is run once. Once run, the Observable of **accidents-over-time** will sit there, causing accident events to be processed on random days - We have our Chaos Monkey!

## Concurrency
Similarly, we also need an Observable of daily reports to be part of the Action Stream.

```js
agent.on('start', () => {
    return interval(1000*60*60*24)  // Every day at the beginning of the day
       .scan(({count}) => ({        // Create a {date, count} Object
           date: new Date(),        //   with today's date
           count: count + 1         //   that increments
       }), {count: 0})              //   starting at zero
}, {
    type: 'dailyReport'     // Add it to the Action Stream as type: 'dailyReport'
}
```

But any time an accident occurs, we need to stop the counting and start again. In other words we need to _cut off_ the previous count. Using Rx-Helper, the above needs only two modifications:

- Start counting on **either** a `start` or an `accident`
- Terminate (and restart) counting upon an `accident`

If you know the `switchMap` operator in RxJS, that is the behavior of such a counter, but let's see how Rx-helper lets us do it:

```js
agent.on(/start|accident/, () => {        // Upon an accident *or* the start of the app
    return interval(1000*60*60*24)
       .scan(({count}) => ({
           date: new Date(),
           count: count + 1
       }), {count: 0})
}, {
    type: 'dailyReport'
    concurrency: 'cutoff'           // Replace the last counter, starting a new one
}
```

Now that is some clean code! If we want to see every event in a log, that's what a filter is for:

```js
agent.addFilter(({ action }) => console.log(action))
```

And now you can plainly see all of our accident-reporting logic, and you're ready to bind it to a view layer.