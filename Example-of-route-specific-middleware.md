Example of how to use route-specific middleware:
```js
const m = bodyParser.urlencoded({ extended: false });
Picker.route('/test', (param, req, res, next) => m(req, res, () => {
  console.log('/test', req.body);
  res.end();
}));
```