**[&laquo; Previous](https://github.com/thexproject/x/wiki/)**

## About

This is the documentation for x, the main DOM manipulation library. Some of the syntax is based off of jQuery, so knowing that might help. Go to the previous Wiki page if you don't know how to set up X in your website.

## Basic Syntax

There are three basic parts of an x operation:

1. A `x` character to access the library.
2. A selector inside of parenthesis (`(` and `)`) to find DOM nodes.
3. A chain of actions.

Here's a simple example:
```javascript
let body = x("body").text();
```

What happened? `x("body")` selected the `body` element in html. `.text()` got the text content of it. Not that you can chain multiple things like `text()` using a dot (`.`).

## The Access Character

The library access character is by default `x`. You can make it anything else, though, with:
```javascript
const newAccessCharacter = x;
```

Simple enough 😄

## The Selector

There are four types of selectors:

1. A JavaScript `Node` object. This represents a DOM node. See the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/API/Node) for it.
2. Another instance of x. This is of the class `xObject`. For example, `x(x("body"))`. That example is quite useless, but this feature can be used sometimes.
3. A query selector such as `"element-name"`, `"#id"`, or `".class"`. In the case of multiple elements x will select the first one it finds. This might change in the future.
4. An element. For example, `x("<p>")` will create a `p` element. It will not be in the DOM, though. You must use `.appendTo()` or `prependTo()` to put it in the DOM.

## `value()`, `text()`, and `html()`

These are getters and setters. If you specify an argument, x will set it to the argument and return itself for chaining. Otherwise, x will return it's contents.

`value()` gets/sets the contents of a form field. `html()` and `text()` both get/set the contents of a non-form-field element, but `text()` treats it as text. [Here](https://stackoverflow.com/a/1910830/8835085)'s a Stack Overflow answer that explains more. It's for jQuery but it still applies for x.

## `append()` and `prepend()`

These methods take one argument - a `Node` object, an x instance (`xObject`), or some HTML code. It will then append/prepend that, and return the newly created element.

Example:
```javascript
x("body").prepend(`
  <div id="newdiv">
    This is a newly prepended element!
  </div>
`);
```

What happened? `x("body")` selected the `body` element and then the `prepend()` function was used on it to prepend a new `div` element into the `body`.

## `appendTo()` and `prependTo()`

These are pretty simple to understand. They just append/prepend the current instance of x to the first argument.

## `classes()`, `addClass()`, and `id()`

If you specify no arguments to `classes()` it will return the list of classes. Otherwise, specify a list of classes like `["button", "button-success"]` as the first argument and it will set them as the classes.

*More coming soon, I'm out to practice the cello...*

**[Next &raquo;](https://github.com/thexproject/x/wiki/xAct/)**