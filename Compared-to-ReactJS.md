## Compared to ReactJS
Another JavaScript library that builds user interfaces you may be familiar with is [`ReactJS`](https://reactjs.org/). This is a simple example using ReactJS compared directly to BuilderJS.

#### ReactJS Example
```javascript
class HelloMessage extends React.Component {
  render() {
    return (
      <div>
        Hello {this.props.name}
      </div>
    );
  }
}

ReactDOM.render(
  <HelloMessage name="World" />,
  mountNode
);
```
#### BuilderJS Example
```javascript
var b = new Builder()

var helloMessage = b.component(
  function(options) {
    return b.div({ text: "Hello " + options.name})
  }
)

b.append(helloMessage({ name: "World" }, { to: mountNode }))
```

> ⚠️ **In case you're worrying**, this is _obviously not_ a full comparison of the abilities of both libraries!