# Lodash FP

In this part of Meiosis, we will look at different strategies for model updates and nesting
components. Keep in mind that Meiosis is very flexible; you can use plain mutation for model
updates if that suits you. You can write your own nesting function if you do not wish to add a
library dependency. That being said, let's explore some libraries that can make model updates and
nesting quite elegant.

## Resources

- [screencast for this section](https://youtu.be/)
[![screencast: Lodash FP](https://img.youtube.com/vi//0.jpg)](https://www.youtube.com/watch?v=)
- [codepen for this section](https://codepen.io/foxdonut/pen/RVRGXW?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Curried Functions

When we started using Lodash to help writing [reusable components](Reusing-Components), we were
able to simplify model updates with `_.set`:

```javascript
editEntryValue: value => update(model => _.set(model, "value", value))
```

We can make this even nicer using [Lodash-FP](https://github.com/lodash/lodash/wiki/FP-Guide).

> The lodash/fp module promotes a more functional programming (FP) friendly style by exporting an
instance of lodash with its methods wrapped to produce immutable auto-curried iteratee-first
data-last methods.

The key parts are **auto-curried** and **data-last**.

A _curried_ function is a function that accepts multiple parameters, but, when passed less than the
total number of parameters, returns a function that accepts the remaining parameters. When all
parameters have been provided, the function returns its result.

So, given a function `const f = (x, y, z) => x + y + z`, a _curried_ version of f could be called
in any of these ways:

```javascript
f(10, 20, 30)
f(10)(20, 30)
f(10, 20)(30)
f(10)(20)(30)
```

Curried functions make it easy to create functions by passing less than the total number of
parameters. A simple example is a curried function `const add = (x, y) => x + y`. You could
write `const increment = add(1)` and then re-use `increment` to add 1 to any number, by
calling `const incremented = increment(number)`.

## Data-Last Functions

_Data-last_ functions change the order of their parameters to put the "configuration" parameters
first and the "data" parameters last. If you look at Lodash's `_.set` function:

```javascript
_.set(model, "value", value)
```

It sets the `"value"` property to `value` on the `model`. That's the important part: it operates
_on the model_. The `model` is the data. In Lodash-FP, the order of the parameters is changed to:

```javascript
_.set("value", value, model)
```

Notice how `model` is now the last parameter. How does this help? Combined with currying, we can
improve our `_.set` call. Previously we had:

```javascript
editEntryValue: value => update(model => _.set(model, "value", value))
```

Using Lodash-FP, we now have:

```javascript
editEntryValue: value => update(model => _.set("value", value, model))
```

## Point-Free Style

A pattern that often occurs when passing functions is:

```javascript
update(x => f(x))
```

You are passing a function that gets `x` and calls `f(x)`. But, you don't need to create a new
function here. You can just pass `f` directly:

```javascript
update(f)
```

Since `f` is already a function that accepts a parameter and returns a result.

We can apply this to our code:

```javascript
update(model => _.set("value", value, model))
```

Since `_.set` is curried, we can call it with just the first two parameters, to get a function of
one parameter:

```javascript
update(model => _.set("value", value)(model))
```

We have the same pattern here, `update(x => f(x))`, where `f` is `_.set("value", value)`, so we can
simplify it to `update(f)`:

```javascript
update(_.set("value", value))
```

Since it is curried, `_.set("value", value)` returns a function of `model`, which we can pass to
`update`. Notice that we don't need to specify the `model` parameter at all! This is called
_point-free_ style.

## More Improvements

In the same manner as we improved our usage of `_.set`, we can also change how we use `_.update`.
Previously, we had:

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => _.update(model, path, modelUpdate));
```

With Lodash FP, `_.update` is data-last, and this becomes

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => _.update(path, modelUpdate, model));
```

Again using currying and the point-free style, we can simplify this to:

```javascript
const nest = (update, path) => modelUpdate =>
  update(_.update(path, modelUpdate));
```

We also had this function to increase a value:

```javascript
increase: value => update(model => _.update(model, "value", _.partial(_.add, value)))
```

We'll change this to data-last:

```javascript
increase: value => update(model => _.update("value", _.partial(_.add, value), model))
```

And to point-free:

```javascript
increase: value => update(_.update("value", _.partial(_.add, value)))
```

Finally, we can go one step further. Since the functions in Lodash-FP are curried, we don't need
to call `_.partial(_.add, value)`. We can just use `_.add(value)`:

```javascript
increase: value => update(_.update("value", _.add(value)))
```

Those are some nice refactorings!

The last one is the `nestComponent` function, which was:

```javascript
const nestComponent = (create, update, path) => {
  const view = create(nest(update, path));
  return model => view(_.get(model, path));
};
```

We need to change the call to `_.get` to put `model` last:

```javascript
const nestComponent = (create, update, path) => {
  const view = create(nest(update, path));
  return model => view(_.get(path, model));
};
```

What we're doing here is calling `_.get(path, model)`, or, passing model to `_.get(path)`, and then
passing the result to `view()`. Calling a function and passing the result to another function is
called `function composition`. With Lodash-FP, we can use `_.flow` for function composition in
left-to-right order. For right-to-left order (which is the usual order for function composition),
there is `_.flowRight`. This is how we'd use `_.flow`:

```javascript
const nestComponent = (create, update, path) => {
  const view = create(nest(update, path));

  // This is equivalent to:
  // return model => view(_.get(path, model));
  return _.flow([_.get(path), view]);
};
```

Using point-free form, we created a function that will pass `model` to `_.get(path)`, and pass
the result of that to `view()`.


## Principles / Takeaways

- We have different ways of writing nice code using functional programming concepts.
- Curried functions support passing less than the total number of parameters to get back a function
that accepts the remaining parameters.
- Data-last functions order their parameters to put the "configuration" parameters first and the
"data" parameters last.
- Using functions that are curried and data-last gives us a nice way of writing _point-free_
style code.
- Lodash FP is a version of Lodash with curried, data-last functions.

## Up Next

Having learned these functional programming concepts, [next](Ramda) we'll look at
[Ramda](http://ramdajs.com), another library with excellent functional programming support.
