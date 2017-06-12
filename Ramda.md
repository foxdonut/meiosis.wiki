# Ramda

In the [previous section](Lodash-FP), we looked at
[Lodash-FP](https://github.com/lodash/lodash/wiki/FP-Guide) to improve our model and nesting
functions. We used curried, data-last functions and point-free style.

[Ramda](http://ramdajs.com) is another fine library for functional programming. From its home
page:

> Ramda emphasizes a purer functional style. Immutability and side-effect free functions are at the
> heart of its design philosophy. This can help you get the job done with simple, elegant code.

While Lodash-FP was created after Lodash had been in existence for a while, Ramda was designed from
the start to provide curried, data-last functions. Choosing between Ramda and Lodash is much like
choosing a code editor, IDE, shell, and so on: the best one is the one that makes _you_ most
productive.

And again, keep in mind that this is not a requirement for using Meiosis.

## Resources

- [screencast for this section](https://youtu.be/)
[![screencast: Ramda](https://img.youtube.com/vi//0.jpg)](https://www.youtube.com/watch?v=)
- [codepen for this section](https://codepen.io/foxdonut/pen/ZKOomr?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Setting a Property

With Lodash-FP, we used `_.set`:

```javascript
editEntryValue: value => update(_.set("value", value))
```

The equivalent function in Ramda is `assoc`:

```javascript
editEntryValue: value => update(R.assoc("value", value))
```

The above is short for `value => update(model => R.assoc("value", value, model))`.
Since `R.assoc` is curried and data-last, we were able to write the code in point-free style.

We could go one step further. Notice that our function takes a `value` and passes it to
`R.assoc("value", value)` which is data-last, and passes the result to `update()`. This is
function composition. We can use `R.compose` to write our function as follows:

```javascript
editEntryValue: R.compose(update, R.assoc("value"))
```

`R.compose` calls functions right-to-left, passing the result of one function to the next.

## Using Lenses

With Lodash-FP, we used `_.update` to update a value using a function:

```javascript
increase: value => update(_.update("value", _.add(value))),
```

Recall that this is the equivalent of

```javascript
increase: value => update(model => _.set("value", _.add(value, _.get("value", model)), model))
```

With Ramda, the equivalent of `_.update` is `R.over`. Instead of just specifying a property,
though, `R.over` expects a [lens](http://ramdajs.com/docs/#lens). In short, a lens is a way of
getting and setting a value on an object. For example, a lens for a nested property can be
created with `R.lensProp("property")`, and for a more deeply nested property,
`R.lensPath(["nested", "property"])`.

Once we've created a lens, we pass it to `R.over` to update the lens target with a function:

```javascript
increase: value => update(model => R.over(R.lensProp("value"), R.add(value), model))
```

Notice that again, `model` is passed as the last argument to the function. Remember that when
we have `x => f(x)`, we can make this more concise with the point-free form, `f`. So, we
can write:

```javascript
increase: value => update(R.over(R.lensProp("value"), R.add(value)))
```

The result of `R.add()` is passed to `R.over()`, which is then passed to `update`. We can
use function composition:

```javascript
increase: value => R.compose(update, R.over(R.lensProp("value")), R.add(value))
```

Now `value` is passed as the last argument, so we can use the point-free form:

```javascript
increase: R.compose(update, R.over(R.lensProp("value")), R.add)
```

These functional programming constructs can be very nice, but perhaps harder to decipher when
we're not used to them. It's up to you to decide how "far" to go. The more concise form is
arguably more elegant, but less explicit as to what is going on.

## Nesting Functions

Our nesting function applies the model update to a nested path:

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => {
    model[path] = modelUpdate(model[path]);
    return model;
  });
```

Putting together `R.lensPath`, `R.over`, `R.compose`, and point-free, we can write:

```javascript
const nest = (update, path) =>
  modelUpdate => update(model => R.over(R.lensPath(path), modelUpdate, model)));

const nest = (update, path) =>
  modelUpdate => update(R.over(R.lensPath(path), modelUpdate)));

const nest = (update, path) =>
  modelUpdate => R.compose(update, R.over(R.lensPath(path)))(modelUpdate);

const nest = (update, path) =>
  R.compose(update, R.over(R.lensPath(path)));
```

Similarly, we can write our `nestComponent` function:

```javascript
const nestComponent = (create, update, path) => {
  const view = create(nest(update, path));

  // return model => view(R.path(path, model));
  // return model => R.compose(view, R.path(path))(model);
  return R.compose(view, R.path(path));
};
```

We can now use our `nestComponent` function by specifying the path as an array:

```javascript
entry: nestComponent(entry.create, update, ["entry"]),
date: nestComponent(date.create, update, ["date"]),
temperature: {
  air: nestComponent(temperature.create, update, ["temperature", "air"]),
  water: nestComponent(temperature.create, update, ["temperature", "water"])
}
```

## Principles / Takeaways

- Ramda is another nice library for functional programming.
- Functions in Ramda are curried and data-last.
- The Meiosis pattern makes it possible, _but not required_, to use functional programming
concepts.

## Up Next

In the [next section](Partial-Lenses), we'll look at using
[partial.lenses](https://github.com/calmm-js/partial.lenses).
