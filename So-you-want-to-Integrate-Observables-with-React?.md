Scenario: You have Observables, and want to use their values in React, using Hooks.

Solution: Subscribe to those Observables and push out their values to the `agent` (which you can think of as a variant of a Subject), using `agent.trigger` - providing a name to go in the `type` field of the event. The Observable values will go in the `payload`. Then pass a function to `useEventHandler` which will react to each named event.

Bonus: You can match on string, Boolean, regex, or function predicate, and call `useEventHandler` as many times as you like - So if you want to log to the console, just try `useEventHandler(true, ({ event }) => console.log(event))`! If the event handler closes over some values that may change (such as state fields provided by other hooks), provide a `deps` property in the 3rd argument to `useEventHandler`.


See the [CodeSandbox](https://codesandbox.io/s/rxjs-react-integration-with-rx-helper-jwqwe) for a full example, and [https://deanius.github.io/rx-helper/](https://deanius.github.io/rx-helper/) for full docs.

```js
function useEventHandler(eventSpec, handler, { deps = [], config = {} } = {}) {
  useEffect(() => {
    // agent.on returns a vanilla RxJS subscription
    const subscription = agent.on(eventSpec, handler, config);
    return () => subscription.unsubscribe();
  }, deps);
}
```

