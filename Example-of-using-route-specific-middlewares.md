For anyone looking for an example on how to do this, here is an example:

```js
const middlewareURLEncoded = bodyParser.urlencoded({ extended: false });

Picker.route('/myroute', middlewareURLEncoded);
Picker.route('/myroute', function(params, req, res, next) {
  // normal route logic
  res.send();
});
```