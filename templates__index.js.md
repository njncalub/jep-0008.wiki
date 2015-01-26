Sample `controllers/index.js` file.

```js
var args = arguments[0] || {};

$.initialize = function() {
    $.initializeViews();
    $.initializeHandlers();
};

$.initializeViews = function() {};

$.initializeHandlers = function() {};

args.initialize && $.initialize();
```