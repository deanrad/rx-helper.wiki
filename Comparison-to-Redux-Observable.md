RxHelper was born after many great conversations with folks in the Redux-Observable chat room, including @jayphelps, and @berkeleytrue. I was convinced that R/O made many cool things possible, but my very first question was _"Why must this coolness live inside a Redux middleware?"_ Some time later, the essence of R/O was distilled into a Redux-less library called the Antares Protocol, which became this RxHelper library.

### The Similarities:

- Specify consequential, possibly async Flux Standard Actions in response to other actions.
- Handle Async side-effects
- Allow front-end apps like SPAs to focus on dispatching a single Action

### The Differences:

- You need Redux for Redux-Observable (R/O), you don't with RxHelper (a store can be added via a [filter]())
- The async takes place *inside* the store, with R/O, outside with RxHelper.
- The one calling `.dispatch` has ways of directly accessing the results of those async operations with RxHelper, not so with R/O
- RxJS Concurrency is utilized in chained `pipe`s with R/O, it's explicitly a configured parameter with RxHelper, thus read and understood and changed more readily

### Vocabulary Differences

Naming is hard. But RxHelper has intentional naming that deviates. Open an Issue or PR if you think a different set of vocabulary might work. I think something like this may work very well by internationalizing some of these terms into different languages. Source code legibility/comprehensibility benefits from code being written in the RxHelper style (..or so says the biased author of the library :) )

- `store.dispatch` ⟺ `agent.process`
- Actions ⟺ Events
- Epics ⟺ Renderers
- store ⟺ agent
- actionsOfType ⟺ `agent.on(eventTypePattern)`
- `mergeMap` ⟺ `parallel`
- `switchMap` ⟺ `cutoff`
- `concatMap` ⟺ `serial`
- `exhaustMap` ⟺ `mute`


