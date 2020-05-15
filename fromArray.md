Convert array range to array view.

```javascript
function fromArray(x, i, I)
// x: an array
// i: begin index [0]
// I: end index [|x|]
```

<br>

```javascript
const xarrayView = require('extra-array-view');

// Example for fromArray
var x = [10, 40, 30, 20, 50];
var y = xarrayView.fromArray(x, 1, 4);
y[0] = 41;
y[1] = 31;
y[2] = 21;
x;
// → [ 10, 41, 31, 21, 50 ]

y.push(60);
// → 5  (NOP, array view is not resizable)

x;
// → [ 10, 41, 31, 21, 50 ]

y.slice(0, 2);
// → [ 41, 31 ]
```

<br>
<br>


## References

- [negative-array - npm : Sindre Sorhus](https://www.npmjs.com/package/negative-array)
- [TypedArray : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray)
- [Array : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [Proxy : MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)


[fromArray]: https://github.com/nodef/extra-array-view/wiki/fromArray
