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

## Lenses

```javascript
increase: value => update(_.update("value", _.add(value))),
```

```javascript
//increase: value => update(model => R.over(R.lensProp("value"), R.add(value), model)),
//increase: value => update(R.over(R.lensProp("value"), R.add(value))),
increase: R.compose(update, R.over(R.lensProp("value")), R.add),
```

```javascript
const nest = (update, path) => modelUpdate => update(_.update(path, modelUpdate));
```

```javascript
const nest = (update, path) => R.compose(update, R.over(R.lensPath(path)));
```

```javascript
return _.flow([_.get(path), view]);
```

```javascript
// return model => view(R.path(path, model));
return R.compose(view, R.path(path));
```

```javascript
entry: nestComponent(entry.create, update, ["entry"]),
date: nestComponent(date.create, update, ["date"]),
temperature: {
  air: nestComponent(temperature.create, update, ["temperature", "air"]),
  water: nestComponent(temperature.create, update, ["temperature", "water"])
}
```

## Principles / Takeaways



## Up Next

In the [next section](Partial-Lenses), we'll look at using
[partial.lenses](https://github.com/calmm-js/partial.lenses).
