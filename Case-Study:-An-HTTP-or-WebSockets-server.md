# How would you use Rx-Helper to build a server?

It may be sufficient to encode an HTTP request like `/api/users?q=bob` as:

```js
{ 
  type: 'http/get',
  payload: {
     path: '/api/users',
     query: { q: 'bob' }
  }
} // FSA representation of /api/users?q=bob
```

But you'd quickly run into trouble. When rendering that response, how does the server know which `response` object to use? In a vanilla Express application, this was easy, so how would you pick an action off an action stream, and still have access to its response object? The answer lies in the `context` field of an Action Stream Item.

The heart of a vanilla [express](https://expressjs.com/) application would look like:

```js
app.get("*", function(request, response) {
  const { path, query } = request
  response.json({ path, query })
})
```

In other case studies with Rx-Helper, we saw code that creates an FSA, populates it, and hands it off to `agent.process`, like this:

```js
agent.process(action)
```

But now, let's include a little more context, as we give the agent its item to process:

```js
app.get("*", function(request, response) {
  const type = "http/" + req.method.toLowerCase()
  const action = { type, payload }

  // Provide the response object in the 2nd parameter 'context'
  agent.process(action, { response })
})
```
As before, we populate a Flux Standard Action object with whatever fields we care about from the request. 
Then we pass it, and an object with a single field "response", containing the Express `response`. Finally, in a renderer, which you'll recall is a function responsible for fulfilling an FSA, we'll be able to ask for the action AND the context:

```js
agent.on("http/get", ({ action, context }) => {
  const { query, path } = action.payload

  // Get our response object from the context
  const { response } = context
  if (path.includes("api")) {
    response.json({ path, query })
  }
})
``` 

# Decoupling - Why?

You may wonder what this buys us, this separation of the request definition and the response fulfillment.

The main benefit comes from the fact that now there is a single object, the action stream, representing ALL requests that come into the website. You can now use all the querying tools that RxJS provides for Observables in order to do things like rate-limiting that weren't feasible to do with conventional express code. Questions that involve the correlation *between* requests like these become easier to answer:

- What requests were also being processed during this one?
- Can we rate-limit by country?

# Demo

Clone the rx-helper repo, and its main startup script will run the server in the file [demos/express](https://github.com/deanius/rx-helper/blob/master/demos/express/index.js)

```
git clone https://github.com/deanius/rx-helper
cd rx-helper && npm install && npm start

http://localhost:3120
```

# Web Sockets

Web Sockets are longer lived then a single request, so it's important that each client has its own renderer, and that the renderer is unsubscribed when that client disconnects. To do this with Rx-Helper will require:

- Naming each renderer uniquely
- Storing a reference to the renderer's subscription

We detect a client connection, and see its unique id like this:

```js
io.on("connection", client => {
  console.log(`Got a client connection: ${client.id}`)

  // set up this client to get notifications via client.emit
})
```

Now we set up that client with a unique renderer. For an example from the [Hotel California] repo:

```js
io.on("connection", client => {
  console.log(`Got a client connection: ${client.id}`)

  const sub = agent.on("setOccupancy",
    ({ action }) => {
      client.emit(action.type, action.payload);
    },
    { name: `client-${client.id}` }
  );

  client.on("disconnect", () => {
    sub.unsubscribe();
    console.log("Client disconnected");
  });
})
  
```

