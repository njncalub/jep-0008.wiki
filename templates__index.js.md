Sample `controllers/index.js` file.

```
var args = arguments[0] || {};

$.initialize = function() {
    $.initializeViews();
    $.initializeHandlers();
};

$.initializeViews = function() {};

$.initializeHandlers = function() {};

args.initialize && $.initialize();
```