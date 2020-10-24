# Configuration

Here is how you can setup routing with Blop

```javascript
import { Router } from './lib/router.blop'

// a simple handler that change the state
def indexHandler(_params, state) {
  state.page = 'index'
  console.log('indexHandler called')
}

// handlers can be async
async def dogPageIndexHandler(params, state) {
  state.page = 'dog'
  console.log('doggyIndexHandler called with', params)
  state.breed = await fetch(`https://dog.ceo/api/breeds/image/random`)
}

// URL params are automatically parsed
def dogPageHandler(params, state) {
  state.page = 'dog'
  console.log('doggyHanlder called with', params)
  state.dogPage.choice = { breed: params.breed, image: params.image }
}

def createRouter(state, global) {
  router = new Router(null, state, global)

  router.add({ path: '/dogs/:breed/:image', name: 'doggy', handler: dogPageHandler })
  router.add({ path: '/dogs', name: 'dog', handler: dogPageIndexHandler })
  router.add({ path: '/', name: 'root', handler: indexHandler })

  // this will call router.go(this.global.location.pathname) and trigger
  // the handler for the current route.
  router.init()
  return router
}
```

## In app bootup

Then the library can be used in your application setup, and liked to the proxied state

```javascript
proxiedState = createState({ dogs: [] })
router = createRouter(proxiedState, window)
```

# Usage in components

Then the router object will always be available on the state object trough the **$** attribute

```javascript
def Links(state) {
  def dogPage(e) {
    state.$.router.go('/dogs')
    e.preventDefault()
  }
  def indexPage(e) {
    state.$.router.go('/')
    e.preventDefault()
  }
  <div>
    <p>
      <a href="/dogs" on={ click: dogPage }>'Dog breed guessing game'</a>
    </p>
    <p>
      <a href="/" on={ click: indexPage }>'Index'</a>
    </p>
  </div>
}
```

