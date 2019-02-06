![](https://i.pinimg.com/236x/73/f5/17/73f51792c3d6380a767de46af3d749df--portland-oregon-oregon-usa.jpg)

A frequent cause of applications becoming unmaintainable messes over time, is when event data which was used in only one, local place, becomes necessary first in a second place, then a third.

Take for example a web form on which customers leave their rating of a product or service, like Yelp.
Let's presume the form is already a Web 2.0 form which submits via AJAX rather than a form post, so that we can think about submitting the entire form (or any part of it) at any time.

It may start out with simple requirements, but then you learn that Google Analytics doesn't work for the marketing department, which already uses MixPanel, and the Ops team wants to see them in New Relic for their alerting capabilities, and now we either need to switch, or multiply publish our events?

Let's see how the _PubSub_ pattern, as implemented by RxHelper, can help us with this.

```html
  <form onSubmit="ajaxIt()" onChange="validate()" />
   <input name="nps" type="range" min=0 max=10/>
   <input name="comment" type="text" required="true" /><!-- note: required=true -->
   <input name="submit" type="submit" value="Send"/>
  </form>
```

Now, at first it's enough to send the form back to your server in the function `onSubmit`. And to update the form's validity in `validate`, But business requirements change, as they will, and usually in the direction of complexity. And now, Business requires that a Google Analytics event is fired for each `change|submit` of the form. So we do it!

```html
<form ... onChange="validate(); sendGoogleAnalytics()" />
```

And although it works, we are really setting ourselves up for a world of pain soon when we have a 3rd destination for events, and that's just the tip of the iceberg. Because right after we ship, we realize that invalid forms are not sending their data to Google Analytics. And customers have been abandoning out of frustration when we say the form is invalid. So even though they entered a rating in the NPS field, we never got the GA event recording that!

This is an example taken from real work in the field. In an ideal world, you could grow software by adding features, and not introduce cross-feature interaction accidentally. In an ideal world, the form would just radiate out information without needing to grow more complicated as that information is used in different ways. What we're describing is using a pub-sub, event sourced style pattern, without requiring any additional processes, message queues or infrastructure to be involved. And RxJS Observables, paired with RxHelper can make this a reality.

# Pub Sub Without Redis ?

Many developers know about pub-sub (aka publish/subscribe) from infrastructure tools like Redis. It's an excellent scalable paradigm, used in the real world all the time. But RxJS Observables bring the power of this paradigm right into the realm of data structures. Observables do to pub-sub what Promises do to async: create an object that represents future responses using present objects, that let you register callbacks so you can _react_ to them when ready.

## Show Me The \$

Let's say we have an instance of `agent` from the `rx-helper` library. This agent, your helper, acts like a mini-Redis inside your single-page app. First— lets write the form event handlers differently, in order to raise an event of type `review/change` to the agent:

```html
<form onChange="publishFormChange" ... />

<script>
  function publishFormChange() {
    let formValues = {}; // get real values
    agent.process({
      type: "review/change",
      payload: formValues
    });
  }
</script>
```

That's all that the form needs to care about - the **Pub** of **PubSub**.
And with an RxHelper agent set up, adding new destinations for a `review/change` event is easy..

```js
agent.on("review/change", ({ action }) => {
  validate(action.payload) ? enableForm() : disableForm();
});

agent.on(/review.*/, ({ action }) => {
  sendGoogleAnalytics(action.payload);
});
```

In fact, the second handler above invokes `sendGoogleAnalytics` for both `review/change` and `review/submit` events, due to it using a Regex matcher. It's cool that RxHelper gives you this flexibility in routing events.

Meanwhile, you can add as many of these handlers as you need, in any declared order in the source code, and you will not have unintended cross-interactions - errors in one can not prevent another from running - their damage is limited to terminating their own handler. Even the code that calls `agent.process` is not affected by these errors, unless it opts in to see them, as shown 2 sections below. RxHelper makes these guarantees, and has them covered in tests so you can rely upon them.

## Concurrency?

Did you know that browsers have a limited # of connections allowed they can use at a time? Ask me how I found out when some of my Google Analytics events got dropped due to event-firing happening too often 😅! App behaviors like this are usually implicitly defined in applications, and hard to change. But RxHelper gives you 4 concurrency modes you can plug in trivially. For example, to ensure that Google Analytics traffic buffers up on a queue so that it uses only one connection, just add a config object with a different `concurrency` option than the default. We also add a name attribute whose purpose will become clear soon.

```js
agent.on(
  /review.*/,
  ({ action }) => {
    sendGoogleAnalytics(action.payload);
  },
  { concurrency: "serial", name: "GA" }
);
```

Other modes exist to cover the cases when we:

- Wouldn't want to resend if we were all ready sending (aka `mute` mode)
- Want to cancel the existing send when told to send a new one (aka `cutoff` mode)

The default, `parallel`, is just to fire whenever told, not trying to limit or defer at all.

## But Did It Work?

Yes, we have success! We've decoupled the form from the consumers of its data, allowing the form to stay simple, even if we add new handlers via `agent.on`. And we decoupled the "operational parameters", the **HOW**, from the business logic, the **WHAT**. But now we feel like we're just firing events into the void - how can we know when the GA event actually completed (and attach an appropriate handler for it if it didn't)?

The answer is that `agent.process(event)` returns an object, which has a `completed` field, and every named hander given to `agent.on` appears as properties under it. As shown here:

```js
// <form onChange="publishFormChange" ... />

function handleGAError(e) { console.error(e) /* for demo purposes only */ }

function publishFormChange() {
  let formValues =  // get values
  const result = agent.process({ type: 'review/change', payload: formValues })
  result.completed.GA.catch(handleGAError)
}
```

Every handler given to `agent.on` gets a field under `result.completed`, including `GA`. And `result.completed` is a Promise for all the handlers that registered (aka subscribed) to that type of action to have finished. They are defined with [Object.defineProperty](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty), and do no work unless you register callbacks upon them, they're just there if you need them. Thank you, helpful friendly agent 👩🏻‍💻!

For more, see [the code documentation](https://deanius.github.io/antares/docs/).

# Summary

Just like the DOM has event bubbling/capturing as a way to trigger multiple consequences, an RxHelper agent allows the same thing, but with your own wiring. And while DOM events are triggered synchronously by default (and thus a failure during the bubble phase prevents further bubbling), the `agent` allows you to register synchronous handlers via `filter`, or, asynchronous, fault-isolated handlers via `on`. These features, as well as concurrency, are there to parameterize common scenarios of event handling, particularly with an eye on the ways applications tend to grow.

The challenge is to use software development patterns that allow for change in the directions you are likely to go, without adding a great deal of complexity, or introducing coupling between modules that slow you down. As the culmination of several years of knowledge derived from working with PubSub systems, Observables, and web apps going back to Web 1.0, RxHelper has what it takes to scale an application, and keep it decoupled for iterations to come. While noone can predict the future, the use of SOLID principles stands the test of time.

Can RxHelper help you? Try it out, and leave some feedback!

_- Dean_

### Footnote

While its is shown in a client-side context, RxHelper can provide similar decoupling and clarity on the server-side with a few additional tweaks, namely passing in the current request with the `context` option to `agent.process`.

### Appendix 1 - the Completed object vs. Other Techniques

While this post illustrates the use of `result.completed` to access to the results of potentially async handlers attached via `agent.on`, it is not the only option. In particular, these handlers, often referred to as "renderers", can be set up to emit their own events. So if we gave the agent a `{ type: 'ga/success' }` event as a result of running `sendGoogleAnalytics`, then either of the following would work as well:

**Attach a renderer for all `ga/success` events:**

```js
agent.process('review/change')
agent.on('ga/success', () => /* do more now that it's done */)
```

**Handle only the next `ga/success` event:**

```js
agent.process("review/change");
agent.nextOfType("ga/success").then(/* do more now that it's done */);
```

**Do something synchronous (like logging) with the `ga/success` event:**

```js
agent.process('review/change')
agent.filter('ga/success', () => /* do something synchronous */)
```
