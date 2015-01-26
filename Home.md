# JEP 8
Similar to [Python's PEP 8 Style Guide](https://www.python.org/dev/peps/pep-0008/), but for Titanium Alloy Code.


## Introduction
This document gives coding conventions for Titanium Alloy projects, but it can also be used for other JavaScipt-based frameworks.

This style guide evolves over time as additional conventions are identified and past conventions are rendered obsolete by changes in the language itself.

Many projects have their own coding style guidelines. In the event of any conflicts, such project-specific guides take precedence for that project.


### IDE of Champions
This guide is made with users of [Sublime Text](http://www.sublimetext.com) in mind. Therefore, the following settings and plug-ins suggested may only apply to this specific brand of text editor.


## Code Lay-out

### Tabs or Spaces?
Spaces are the preferred indentation method. Tabs should be used solely to remain consistent with code that is already indented with tabs. If your project is still in the early days of development, it is recommended to enforce the usage of spaces instead of tabs to make development easier later on.

For Sublime Text users, you can set the following variables on your `Preferences.sublime-settings` file:
```json
"draw_white_space": "all",
"translate_tabs_to_spaces": true,
```

### Indentation
Use 4 spaces per indentation level in all types of files (`.xml`, `.tss`, and `.js`).

Blank lines inside the same scope should retain their spaces (disable automatic white space trimming) to allow faster reordering and cleaner coding.

For Sublime Text users, you can set the following variables on your `Preferences.sublime-settings` file:
```json
"tab_size": 4,
"trim_automatic_white_space": false,
"trim_trailing_white_space_on_save": false,
```

You can also install [TrailingSpaces](https://github.com/SublimeText/TrailingSpaces) to only keep the relevant white spaces in your code.

For your views, use separate lines for the tag's `class`, and `id` definitions. Always add the classes on the first line, and then the `id` on the next. Use additional spaces to align the start of the next line with the starting character of the first definition.

```xml
<View class="dash-button"
      id="vwProfileSettings">
    <Label class="dash-button-text"
           text="Settings" />
</View>
```

### The Equals Sign and the Colon
Some operators are easier to read and understand when they are aligned.

```js
var lastName  = "Smith",
    firstName = "John",
    someFunc  = function() {};

var ctrl = Alloy.createController("index", {
    someVar : 1,
    thisFunc: someFunc,
});
```

Don't align everything. If a line has a difference of greater than 5 characters, it is better to leave that line alone.
```css
".some-label": {
    height: "50dp",
    width : "150dp",
    color : "#ffffff",
    backgroundColor: "#333333",
}
```

### Trailing Commas
Like Python, it’s easier to add more elements because you don’t have to remember to add a comma to the previous line. The lines can also be reordered without creating a syntax error. This is normally not allowed in JSON. But in frameworks like Titanium Alloy that compiles to vanilla JavaScript, trailing commas can be added. 

```js
var box = {
    "id": 1,
};

var list = [
    "apple",
    "banana",
    "carrot",
];
```


### Maximum Line Length
The usual practice is to limit all lines to a maximum of 79 characters. But it is acceptable to use a healthy range of 80 to 120 characters as the upper limit.

For Sublime Text users, you can set the following variables on your `Preferences.sublime-settings` file:
```json
"rulers":
[
    80,
    100
],
```

If you often find yourself going above the upper limit, you can try limiting your variable names to a shorter but more descriptive version.


### Blank Lines
**Top-level variable and function definitions**

Start the file with the `var args` definition, followed by the require statements, and then the global variable definitions. Separate each group in the top-level with a single blank line.

```js
// start the top-level with the var args definition

// add require/import statements here

// then the global variable definitions
```

**Lower-level**

Use two blank lines to separate the top-level and bottom-level of your code. Separate each variable and function definition with a single blank line.

```js
// function definition

// function definition

// function definition
```

After that, your controller files might look something like this.

```js
var args = arguments[0] || {};

var _ = require("alloy/underscore");
var Q = require("vendors/q");
var utils = require("utils");

var BASE_DPI = 160;


$.initialize = function() {
    $.intializeViews();
    $.intializeHandlers();
};

$.intializeViews = function() {};

$.intializeHandlers = function() {};
```

Always add a blank EOF line at the end of your files.

For Sublime Text users, you can set the following variables on your `Preferences.sublime-settings` file:
```json
"ensure_newline_at_eof_on_save": true,
```

## Naming Conventions
### IDs and Classes
For the `id`, use a similar [Leszynski-style naming convention](http://www.dataschenk.com/DS-00008-BE/Leszynski-Naming-Convention/) based on the tag names. Add the tag name prefix and the descriptor and use mixedCase. Only add an `id` to a tag, when you need it.

| Common Tag Names | Prefix |
|------------------|--------|
| Window           | win    |
| View             | vw     |
| Label            | lbl    |
| TextField        | txt    |
| ImageView        | img    |

For the `class`, use a descriptive name that can identify the group the object belongs to. Don't use mixedCase for class names. Instead, choose a name that uses lowercase characters and dashes.

```xml
<View class="auth-button"
      id="vwSignUp">
    <Label class="auth-button-text"
           text="Sign up" />
</View>
```

To feel more natural, you can use a more descriptive tag prefix for Views based on their use in your application. Such as using `opt` for custom radio buttons, or `btn` for custom buttons. Thus, you can also use `btnSignUp` as the `id` for the View in the above example.

### Function Names
Function names should be in mixedCase. If you need the functions controller-wide, you can add it to the current controller `$`. If you need it app-wide, you can add it to `Alloy.Globals`.

To avoid confusion, you can start function names with a prefix to group them by their use.

| Prefix | Description                |
|--------|----------------------------|
| prep   | To prepare an object       |
| init   | To initialize an object    |
| on     | For use in event handlers  |
| do     | To call/activate an action |
| nuke   | To delete an object        |

```js
$.prepScoresTable = function() {};
$.initHandlers = function() {};
$.onWindowOpened = function() {};
$.doNotifyUser = function() {};
$.nukeCurrentVideo = function() {};
```

### Directories and Files
It is recommended to use lowercase characters and dashes(`-`) for your directories. For your files, you can use lowercase characters and double underscores(`__`). You can also add a prefix for assets to group them together by type or by the page they are needed. E.g. `icon__` for logo type images and `auth__` for those needed in the auth pages.

```
views/
    auth/
        index.xml
        login.xml
        signup.xml
    static-pages/
        about.xml
        terms.xml
    index.xml
assets/
    button/
        auth__authenticate.png
        auth__accept.png
    logo/
        icon__facebook.png
        icon__google.png
```