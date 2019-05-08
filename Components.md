## What are Blop Components?

Blop Components are simple functions. Those functions can be used like pseudo HTML Element inside other functions:

```javascript
Input = (attributes, children) => {
  <label>
    = attributes.label
    <input name=attributes.name value=attributes.value
       type=attributes.type || "text" />
  </label>
}

LoginForm = (attribues) => {
  <form>
    <Input label='Username' name='username' value='' />
    <Input label='Password' name='password' type='password' value='' />
  </form>
}
```

The `Input` function is regonised by Blop as a Component because its name is capitalised. Behind the scene Blop will call the `Input` function passing 2 parameters:

 1. The first parameter is an object which properties are the attributes of the pseudo HTML element
 2. The second parameter is the list of children of this element (empty if the element is an orphan)

## Component State

If you need one this component to retain some internal you can store it globally, or on of this attributes.
But if you don't mind losing the state in case of a page reload there is an easier way with the `setState` function:

Signature: `function useState(initial: any): { value: any, setState: Function }`

```javascript
import { useState } from 'blop'

Counter = (attributes, children) => {
  { value as counter, setState } = useState(0)
  increase = () => setState(counter + 1)
  decrease = () => setState(counter - 1)
  <div>
      <button on={ click: increase }>'increase'</button>
      <button on={ click: decrease }>'decrease'</button>
      <b style={ 'font-size': '20px' }>' 'counter' '</b>
  </div>
}
```

Blop runtime will store this state internally and will set it back up correctly next time the Component is called. Calling `setState` trigger a partial re-render of the Component itself.

## Component Context

The `useContext` function setup a way for a component to communicate values down to its own children.

Signature: `function useContext(name: string): { value: any, setContext: Function }`

```javascript
import { useContext } from 'blop'

ContextConsumer = (attributes, children) => {
  { value } = useContext('specialNumber')
  <p>value</p>
}

ContextHolder = (attributes) => {
  { setContext } = useContext('specialNumber')
  setContext(Math.random())
  changeValue = () => setContext(Math.random())
  <div>
    <ContextConsumer />
    <button on={ click: changeValue }>'Change value of the context'</button>
  </div>
}
```

`useContext` allow you to pass values down the tree while still being segregated hierarchically.
Changing a context value in a parent will trigger a re-render in the listening children components.

Children passed down to a component as a second parameter will not have access its context. It is because those children are rendered/called in the parent Component before being passed down.