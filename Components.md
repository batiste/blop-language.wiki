## What are Blop Components?

Blop are simple functions. Those function can be used as they were pseudo HTML Element inside another function:

```javascript
Input = (attributes, children) => {
  <label>
    = attributes.label
    <input name=attributes.name type=attributes.type || "text" value=attributes.value />
  </label>
}

LoginForm = (attribues) => {
  <form>
    <Input label='Username' name='username' value='' />
    <Input label='Password' name='password' type='password' value='' />
  </form>
}
```

The `Input` function is accepted by Blop as a special function because its name is capitalised. Behind the scene Blop will call the `Input` function passing 2 parameters:

 1. Attributes which are the named expressions inside the pseudo HTML attributes
 1. The list of children of this element (empty if the element is an orphan)

## State

If you need one this component to retain some internal you can store it globally, or on of this attributes.
But if you don't mind losing the state in case of a page reload there is an easier way with the `setState` function:

```javascript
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

Blop runtime will store this state internally and will set ip back correctly next time the Component is called. Calling `setState` trigger a partial re-render of the Component itself.

## Context

TBD