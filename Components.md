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

If you need one this component to retain some internal you can store it globally, or by modifying one of its attributes.
If you don't mind losing the state when the component is destroyed you can use the `setState` function:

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

The `lifecycle` function offers a way for a component access [the lifecycle hooks of Snabbdom](https://github.com/snabbdom/snabbdom/#hooks). It has a similar effect to passing the `hooks` object to the first VDOM node of the Component.

Signature: `node.lifecycle({ init: Function (vnode), remove: Function (vnode, callback), ... })`

```javascript
ClickCounter = (attributes, children, node) => {
  { value as counter, setState, getState } = node.useState('counter', 0)
  increase = () => {
    // need to use getState here as counter value
    // gets captured in increase and never changes
    setState(getState() + 1)
  }
  node.lifecycle({
    init: (vnode) => document.addEventListener('click', increase),
    remove: (vnode, removeCallback) => {
      document.removeEventListener('click', increase)
      removeCallback()
    }
  })
  <p>counter</p>
}
```

It could have also been written

```javascript
ClickCounter = (attributes, children, node) => {
  { value as counter, setState, getState } = node.useState('counter', 0)
  increase = () => {
    // need to use getState here as counter value
    // gets captured in increase and never changes
    setState(getState() + 1)
  }
  hooks = {
    init: (vnode) => document.addEventListener('click', increase),
    remove: (vnode, removeCallback) => {
      document.removeEventListener('click', increase)
      removeCallback()
    }
  }
  <p hooks>counter</p>
}
```

Now imagine you don't have a hold on the a virtual DOM node because the rendering is delegated to another function

```javascript
renderClickCounter = (value) => <p>value</p>

ClickCounter = (attributes, children, node) => {
  { value as counter, setState, getState } = node.useState('counter', 0)
  increase = () => {
    // need to use getState here as counter value
    // gets captured in increase and never changes
    setState(getState() + 1)
  }
  node.lifecycle({
    init: (vnode) => document.addEventListener('click', increase),
    remove: (vnode, removeCallback) => {
      document.removeEventListener('click', increase)
      removeCallback()
    }
  })
  return renderClickCounter(counter)
}
```

Here `node.lifecycle§ becomes handy has it will find the first virtual node return by the `renderClickCounter` function at runtime and attach the desired lifecycle hooks to it.