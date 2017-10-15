# How it works?
The `$` is the object that will help you test everything in EyeJS. You already saw it in the core language page, here is a quick example:
```js
eye.test("$ demo", "node",
   $ => $(1).is('number')
)
```
So, let's analyze what's happening. We first start by creating a new test that is called `$ demo`. Then, we say that it will be a `node` based test.

After, we have `$ => $(...`. If you're already familiar with ES6, you know that it means:
```js
$ => $(1).is('number')
          |
          v
function ($) {
    return $(1).is('number')
}
```

Which means that we can use operators on it. Let's say you want the 'not' operator, you simply can use:
```js
$ => !$(1).is('number')
```

----

### ⚠️ Questions?
Don't hesitate to ask your questions ⁉️ in the issue part 😁 