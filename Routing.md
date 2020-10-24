# Routing

Here is how you can setup routing with Blop

```javascript
import { Router } from './lib/router.blop'

async def indexHandler(_params, state) {
  state.page = 'index'
  console.log('indexHandler called')
}

async def dogPageIndexHandler(params, state) {
  state.page = 'dog'
  console.log('doggyIndexHandler called with', params)
  state.breed = await fetch(`https://dog.ceo/api/breeds/image/random`)
}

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

  router.init()
  return router
}
```