![](https://i.pinimg.com/236x/73/f5/17/73f51792c3d6380a767de46af3d749df--portland-oregon-oregon-usa.jpg)

Take for example a web form on which customers leave their rating of a product or service, like Yelp.
Let's presume the form is already a Web 2.0 form which submits via AJAX rather than a form post, so that we can think about submitting the entire form (or any part of it) at any time.

```html
  <form onSubmit="ajaxIt()" onChange="validate()" />
   <input name="nps" type="range" min=0 max=10/>
   <input name="comment" type="text" required="true" /><!-- note: required=true -->
   <input name="submit" type="submit" value="Send"/> 
  </form>
```

Now, at first it's enough to send the form back to your server in the function `onSubmit`. And to update the form's validity in `validate`, But business requirements change, as they will, and usually in the direction of complexity. Because now, business requires that a Google Analytics event is fired at the same time.

And although we update our form's onChange handler for this event, we are really setting ourselves up for a world of pain soon when we have a 3rd destination before events.

```html
  <form ... onChange="validate(); sendGoogleAnalytics()" />
```

And that's just the tip of the iceberg. Because right after we ship, we realize that invalid forms are not sending their data to Google Analytics. And customers have been abandoning out of frustration when we say the form is invalid. So even though they entered a rating in the NPS field, we never got Google Analytics of that. 

This is an example taken from real work in the field. In an ideal world, you could grow software by adding features, and not introduce cross-feature interaction accidentally. In an ideal world, the form would just radiate out information without needing to grow more complicated as that information is used in different ways. What we're describing is using a pub-sub, event sourced style pattern, without requiring any additional processes, message queues or infrastructure to be involved. And RxJS Observables, paired with RxHelper can make this a reality.

# Pub Sub Without Redis ?
Many developers know about pub-sub (aka publish/subscribe) from infrastructure tools like Redis. It's an excellent scalable paradigm, used in the real world all the time. But RxJS Observables bring the power of this paradigm right into the realm of data structures. Observables do to pub-sub what Promises do to async: create an object that represents future responses using present objects, that let you register callbacks so you can *react* to them when ready.

## Show Me The Money$

Let's say we have an instance of `agent` from the `rx-helper` library. This can be like a little mini-Redis inside your single-page app. First lets write the form event handling differently, to raise an event of type `review/change` to the agent:

```html
<form onChange="publishFormChange" ... />

<script>
function publishFormChange() {
  let formValues =  // get values
  agent.process({ type: 'review/change', payload: formValues })
}
</script>
```

And with an agent set up, adding new destinations for a `review/change` event is easy..

```js

agent.on('review/change',
    ({ action }) => {  validate(action.payload) ? enableForm() : disableForm() })

agent.on(/review.*/,
    ({ action }) => {  sendGoogleAnalytics(action.payload) })

```

In fact, the second handler above invokes `sendGoogleAnalytics` for both `review/change` and `review/submit` events, due to it using a Regex matcher. RxHelper gives you this flexibility in routing events. Meanwhile, you can add as many of these handlers as you need, in any declared order in the source code, and you will not have unintended cross-interactions - errors in one can not prevent another from running - their damage is limited to shutting down their own handler. Even the code that calls `agent.process` is not affected by these errors, by default. RxHelper makes these guarantees, and has them covered in tests so you can rely upon them.

## Concurrency?

Did you know that browsers have a limited # of connections allowed they can use at a time? Ask me how I found out when some of my Google Analytics events got dropped due to the event-firing happening too often 😅! App behaviors like this are usually implicitly defined in applications, and hard to change. But RxHelper gives you 4 concurrency modes you can plug in trivially. For example, to ensure that Google Analytics traffic buffers up on a queue so that it uses only one connection, just add a config object with a different `concurrency` option than the default. We also add a name attribute whose purpose will become clear soon.

```
agent.on(/review.*/,
    ({ action }) => {  sendGoogleAnalytics(action.payload) },
    { concurrency: 'serial', name: 'GA' })
```

## But Did It Work?

Partial success! We've decoupled the form from the consumers of its data, allowing the form to stay simpler, even if we add new handlers via `agent.on`. But now we feel like we're just firing events into the void - how can we know when the GA event actually completed (and attach an appropriate handler for it if it didn't)? 

The answer is that `agent.process(event)` returns an object, which has a `completed` field, and every named hander given to `agent.on` appears as properties under it. The code will illustrate:

```js
// <form onChange="publishFormChange" ... />

const handleGAError = e => console.error(e)

function publishFormChange() {
  let formValues =  // get values
  const result = agent.process({ type: 'review/change', payload: formValues })
  result.completed.GA.catch(handleGAError)
}  
```

Every handler given to `agent.on` has a field under `result.completed`, including `GA`. And `result.completed` is a Promise for all the handlers that registered (aka subscribed) to that type of action to have finished. They are defined with [Object.defineProperty](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty), and do no work unless you register callbacks upon them.

For more, see [the code documentation](https://deanius.github.io/antares/docs/).

# Summary
The challenge is to use software development patterns that allow for change in the directions you are likely to go, without adding a great deal of complexity, or introducing coupling (meaning: _unintended interactions or consequences_). Being the culmination of several years working with PubSub systems, Observables, and web apps going back to Web 1.0, RxHelper has what it takes to scale an application, and keep it decoupled for iterations and iterations. 

While its is shown in a client-side context, it can provide similar decoupling and clarity on the server side as well. Can it help you? Try it out, and leave some feedback!

_- Dean_

### Appendix 1 - the Completed object vs. Other Techniques
While this post illustrates the use of `result.completed` to access to the results of potentially async handlers attached via `agent.on`, it is not the only option. In particular, these handlers, often referred to as "renderers", can be set up to emit their own events. So if we gave the agent a `{ type: 'ga/success' }` event as a result of running `sendGoogleAnalytics`, then the following would work:

```js
agent.process('review/change')
agent.nextOfType('ga/success').then( /* do more now that it's done */ )
```