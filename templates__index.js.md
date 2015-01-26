Sample `controllers/index.js` file.

```js
var args = arguments[0] || {};

var _ = require("alloy/underscore");


$.initialize = function() {
    $.initializeViews();
    $.initializeHandlers();
};

$.initializeViews = function() {};

$.initializeHandlers = function() {};

$.initialize();
```