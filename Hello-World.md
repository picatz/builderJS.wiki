How can someone program anything without providing a [`Hello World`](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) example?

# Input
```javascript
<!DOCTYPE html>
<html>
  <body>
    <script src="builder.js"></script>
    <script>
      // Builder module
      var b = new Builder();
  
      // create basic h1 heading element
      var helloWorld = b.heading({ text: "Hello World!" })
      
      // add the h1 tag to the document body
      b.append(helloWorld)
    </script>
  </body>
</html>
```
# Output
Appended to the document body.
```html
<h1>Hello World!</h1>
```
#### We're Done
> 🎉 **That's all there is to it!**