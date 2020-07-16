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

A more complete example containing [an infinite loop avoidance](https://github.com/batiste/blop-language/blob/master/example/client.blop)