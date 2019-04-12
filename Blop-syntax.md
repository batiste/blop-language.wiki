# Blop language syntax

## Import syntax

### Grammar

```javascript
import <name> from <file>
import { <name>:<rename>[, <name>:<rename>]* } from <file>
import <file> as <name>
import <file>
```

### Examples

```javascript
import Index from './index.blop'
import { createRouter, createRoute } from './routing.blop'
import 'webpack-dev-middleware' as middleware
import 'express'
```

## Function syntax

### Grammar

```javascript
async? def name? (<parameters>)annotation? { <statements> }
async? (<parameters>)annotation? => { <statements> }
async? (<parameters>)annotation? => <expression>
```

### Examples

```javascript
def dogPageHandler(params, state) {}
async def memePageHandler(params, state) {}
(a, b): number => a + b
```

## Condition syntax

### Grammar

```javascript
if <expression> { <statements> }
if <expression> { <statements> } else { <statements> }
if <expression> { <statements> } elseif <expression> { <statements> }
if <expression> { <statements> } elseif <expression> { <statements> } else { <statements> }
```

### Examples

```javascript
def index(state)
  if state.page == 'dog' {
    <DogPage state=state></DogPage>
  } elseif state.page == 'meme' {
    <MemePage state=state></MemePage>
  } else {
    <span>'No pages'</span>
  }
}
```

## Virtual DOM statements

### Grammar

```javascript
<name <attributes>/>
<name <attributes>><statements></name>
<name <attributes>><expression></name>
```

### Examples

Virtual DOM expression need to be declared inside a function

```javascript
def button(label) {
  <div class="col">
    <button class="btn" on={ click: alert("oki") }>label</button>
  </div>
}
```

You can output string nodes by using the assignment syntax 

```javascript
def button(name) {
  <button class="btn">
    = "Our nice button is named: "
    = name
  </button>
}
```

You can mix any statements of the language inside your virtual nodes (conditional, loops, other functions, other virtual nodes functions)

```javascript
def button(number) {
  <button class="btn">
    if number > 100 {
      = "Big number "
    } else {
      <span>'small number'</span>
    }
  </button>
}
```

### Virtual DOM Components

If you capitalise a function, you can use it as a Component within the virtual DOM. A component
receive the attributes in an object as a first parameter, and the node children as a second parameter.

```javascript
def Button(attributes, children) {
  <button class=attributes.class>children</button>
}

def index() {
  <div>
    <Button class='btn'>'Index page'</Button>
  </div>
}
```




