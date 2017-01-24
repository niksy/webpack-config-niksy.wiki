Similar to `paths` in Browserify.

```js
var path = require('path');

module.exports = {
	// ...
	resolve: {
		root: [
			path.resolve(__dirname, 'local_modules')
		]
	}
};
```

## References

* https://github.com/webpack/webpack/issues/472#issuecomment-55706013