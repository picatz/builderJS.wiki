## builderJS

> 👷  Simple, composable HTML builder.

This tiny 'lil library, that's about only `12K` in size provides a thin wrapper around JavaScript's native functions providing you the ability to dynamically and optionally statically build up HTML content.

### UnOpinionated Composability

The composability builderJS provides is really whatever you want it to be. The only tool builderJS provides to create your components is the `component()` function.

> The source code for the `component()` function is dead simple.
```javascript
this.component = function(process) {
  return process
}
```
The `component()` is just a function that accepts anything and returns it. This provides a small bit of optional syntactic sugar that doesn't get in the way and gets out of the way whenever you don't want to use it.

#### `component()` function use cases
Builds a statically built `div` component.
```javascript
# build
var staticComponent = b.component(b.div())

# use
staticComponent
```
Builds a dynamically built `div` component function.
```javascript
# build
var dynamicComponent = function() { b.component(b.div()) }

# use
dynamicComponent()
```
Return a dynamically built `div` component that accepts options.
```javascript
# build
var dynamicOptionsComponent = function(options = {}) { b.component(b.div(options)) }

# use
dynamicOptionsComponent()
# or 
dynamicOptionsComponent({ id: "example" })
```
Builds a statically built `div` component in the `div` key for the component.
```javascript
# build
var staticComponentStyle = b.component({ 
  div: b.div()
})

# use
staticComponentStyle.div
```
Builds a dynamically built `div` component in the `div` key for the component.
```javascript
# build
var dynamicComponentStyle = b.component({ 
  div: function() { b.div() }
})

# use
dynamicComponentStyle.div()
```
Builds a dynamically built `div` component in the `div` key for the component that accepts options.
```javascript
# build
var dynamicOptionsComponentStyle = b.component({ 
  div: function(options = {}) { b.component(b.div(options)) }
})

# use
dynamicOptionsComponentStyle.div()
# or 
dynamicOptionsComponentStyle.div({ id: "example" })
```
Builds a dynamically built `div` component in the `div` key for the component that accepts options with default options.
```javascript
# build
var dynamicOptions2ComponentStyle = b.component({ 
  div: function(options = { id: "example" }) { b.component(b.div(options)) }
})

# use
dynamicOptions2ComponentStyle.div()
# or 
dynamicOptions2ComponentStyle.div({ id: "differentExample" })
```