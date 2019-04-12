# Blop language syntax

## Import syntax

Grammar

```javascript
import <name> from <file>
import { <name>:<rename>[, <name>:<rename>]* } from <file>
import <file> as <name>
import <file>
```

Examples

```javascript
import Index from './index.blop'
import { createRouter, createRoute } from './routing.blop'
import 'webpack-dev-middleware' as middleware
import 'express'
```

## Function syntax

Grammar

```javascript
async? def name? (<parameters>)annotation? { <function-body> }
async? (<parameters>)annotation? => { <function-body> }
async? (<parameters>)annotation? => <expression>
```
Examples

```javascript
def dogPageHandler(params, state) {}
async def memePageHandler(params, state) {}
(a, b): number => a + b
```
