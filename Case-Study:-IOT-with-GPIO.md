Click on the video below, for a demo of the application whose code we'll be describing in this post:

[![Watch the video](https://img.youtube.com/vi/FXsmP8vXq6Y/maxresdefault.jpg)](https://youtu.be/FXsmP8vXq6Y)

# Startup

## Establish A Known-Good State
Like in other case studies, we make use of an action named 'startup', upon which we can trigger various consequences.

```js
const { agent } = require('rx-helper');
setupAgent();
agent.process({ type: 'startup' })

function setupAgent(){ 
  // setup what is to be done on startup here..
}
```

Then, we ensure that the agent does some useful things on startup:

```js
function setupAgent(){ 
  agent.on('startup', () => {
    rpio.init({ mapping: "gpio" });
    rpio.pud(buttonPin, rpio.PULL_DOWN);

    [statusPin, greenPin, redPin].forEach(pin => {
      rpio.open(pin, rpio.OUTPUT, rpio.LOW);
    });

    setStatus(true);
    setRed(false);
    setGreen(false);
  })
}
```

Here, we take care of some required initialization for `rpio`, the node library we're using to communicate via `gpio` to the pins of the raspberry pi. Exactly what a pull-down resistor does is a little out-of-scope, but our goal on startup here is to ensure the system and its 3 possible illuminations are correct.

## Change Colors
The implementation of `setRed(true|false)` is pretty straightforward, and we generalize the `set*` functions by declaring a `setColor` action type that we can handle like this:

```js

  agent.on("setColor", ({ action }) => {
    const color = action.payload;
    switch (color) {
      case "red":
        setRed(true);
        break;
      case "green":
        setGreen(true);
        break;
      case "off":
        setRed(false);
        setGreen(false);
        break;
    }
  });
```

This will allow us to set colors not just by function calls, but indirectly by telling the `agent` to `process` an action of type `setColor`, whose payload is one of "red", "green", or "off". This will allow us to do the LED blinking on startup we call "The Startup Dance"

## Do the Startup Dance

One of my favorite metaphors for RxJS Observables is a dance. A dance is a series of movements over time, and an Observable is a series of events over time. Upon startup, we blinked the lock LED red. This means we processed some "setColor" actions with a certain timing. The code is pretty transparent:

```js
  agent.on("start", () => {
      return concat(
        after(500, "red"),
        after(500, "off"),
        after(500, "red"),
        after(500, "off"),
        after(500, "red"),
        after(500, "off"),
        after(500, "red")
      );
    },
    { type: "setColor" }
  );
```

Starting from the middle, you have the most elegant way of emitting items over time that I know of.

We `return` an Observable that is the concatenation (aka sequence) of various colors, emitted after the specified number of milliseconds. How's that for readable? `after`, the setTimeout I always wanted, returns an Observable of its second argument (or its second argument's return value if provided a function), after the specified amount of time. Then the RxJS `concat` function specifies we want them one after another. The timings are not cumulative - they define a stages' timing with respect to the previous stage. 

When a function passed to `agent.on` returns an Observable, we can cause the emitted items to be processed back through the agent if we specify a `type` for the actions that enclose these payloads. The config object containing `{ type: "setColor" }` is what specifies that as the Startup Dance Observable emits color names, they should be turned into processed actions of type `setColor`.

See? Easy peasy! That's how we do the Startup Dance!

# Unlocking With the Button

One of the mantras of Rx-Helper is that you should have an Observable of any outside input to your application, and a button press is one of these inputs.

TODO

# References

- `after` operator (the setTimeout you've always wanted)


# The Code
Here you go, on [Github](https://github.com/deanius/Raspberry-Pi-Simple-Web-GPIO-GUI/blob/master/app.js)