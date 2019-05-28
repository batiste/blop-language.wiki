## What are Blop Components?

Blop Components are simple functions. Those functions can be used like pseudo HTML Element inside other functions:

```javascript
Input = (attributes, children, node) => {
  <label>
    = attributes.label
    <input name=attributes.name value=attributes.value
       type=attributes.type || "text" />
  </label>
}

LoginForm = (attributes, children, node) => {
  <form>
    <Input label='Username' name='username' value='' />
    <Input label='Password' name='password' type='password' value='' />
  </form>
}
```

The `Input` function is recognised by Blop as a Component because its name is capitalised. Behind the scene Blop will call the `Input` function passing 3 parameters:

 1. The 1st parameter is an object which properties are the attributes of the pseudo HTML element.
 2. The 2nd parameter is the list of children of this element (empty if the element is an orphan).
 3. The 3rd parameter give access to certain runtime functions specific to this Component.

## Component State

If you need one this component to retain some value you can store it globally, or by modifying one of its attributes.
In the other hand, if the state is not meant to be stored long term and you don't mind losing it state when the component is destroyed then the `setState` function is what you need:

Signature: `node.useState(name: string, initial: any): { value: any, setState: Function }`

```javascript
Counter = (attributes, children, node) => {
  { value as counter, setState } = node.useState('counter', 0)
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

Signature: `node.useContext(name: string, initialValue: any): { value: any, setContext: Function }`

```javascript
ContextConsumer = (attributes, children, node) => {
  { value } = node.useContext('specialNumber')
  <p>value</p>
}

ContextHolder = (attributes, children, node) => {
  { setContext } = node.useContext('specialNumber', Math.random())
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

## Component Lifecycle

The `lifecycle` function accept an object with a `mount` and an `unmount`
Signature: `node.lifecycle({ mount: Function, unmount: Function })`

Those hooks are called when a once when a component is created and once when it is destroyed.

```javascript
def useWindowWidth(node) {
  { value as width, setState as setWidth } = node.useState('width', window.innerWidth)
  handleResize = () => setWidth(window.innerWidth)
  node.lifecycle({
    mount: () => {
      console.log('mount useWindowWidth')
      window.addEventListener('resize', handleResize)
    },
    unmount: () => {
      console.log('unmount useWindowWidth')
      window.removeEventListener('resize', handleResize)
    }
  })
  return width
}

WidthReactive = (attributes, children, node) => {
  width = useWindowWidth(node)
  <p>width</p>
}
```
