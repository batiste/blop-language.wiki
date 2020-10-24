Blop offers a small library to handle state management changes based on the Proxy API.

A basic setup on the client would look like this:

```javascript
import { createState } from './state.blop'
import { Index } from './index.blop'

proxiedState = createState({ todoList: [] })

// The render function for this application
render = () => {
  proxiedState.$.flush() // full re-render: we can flush all recorded state changes
  tree = Index(proxiedState)
  console.log('Client renderer executed')
  return tree
}

// Boot up the app on the client
{ refresh, init } = mount(document.getElementById('app'), render)
init()

// listen to any state change, and refresh when that happens
proxiedState.$.listen((path) => {
  refresh((time) => {
    if time > 50 => console.log(`Slow rendering time `time`ms triggered by `path``)
  })
})
```

Then the state can be used like any other component parameter in your components:

```javascript
Index = (state) => {
  async def fetchData(e) {
    // you can read any data from the state without side effect
    response = await fetch(state.fetchURL)
    // when state is changed, a full re-render of the application is scheduled
    state.dogs = response.dogs
  }
  <div>
    <button class="btn" on={ click: fetchData() }>'Fetch data'</button>
    for dogs in state.dogs {
      <p>dog.breed</p>
    }
  </div>
}
```

A more complete example containing [an infinite loop avoidance](https://github.com/batiste/blop-language/blob/master/example/client.blop)