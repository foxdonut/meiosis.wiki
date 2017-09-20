# Immutable.js

**WARNING: this article needs an update. I will update it ASAP!**

[Immutable.js](https://facebook.github.io/immutable-js/) provides many immutable
[persistent data structures](https://en.wikipedia.org/wiki/Persistent_data_structure).

From the home page:

> These data structures are highly efficient on modern JavaScript VMs by using structural sharing
via hash maps tries and vector tries as popularized by Clojure and Scala, minimizing the need to
copy or cache data.

> Immutable.js also provides a lazy Seq, allowing efficient chaining of collection methods like
map and filter without creating intermediate representations.

## Resources

- [code for this section](http://plnkr.co/edit/H2sLtL?p=preview)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Immutable.js is Different

Immutable.js is unlike what we've seen so far. With Lodash, Ramda, and Partial Lenses, we use
plain JavaScript objects, pass them to functions provided by those libraries, and get plain
JavaScript objects back.

With Immutable.js, we work with the objects that it provides. These objects provide methods
for getting and setting data. As the name implies, setting data does not change the original
object; instead, it returns a different object. Guarantees that objects do not change, and
therefore can be considered equal with strict `===`, can be used for performance optimizations.

Put another way, as the documentation states, Immutable.js objects are better seen as _values_.
Objects are mutable, and can change over time. Values never change. The value `42` is always
`42`. If you add `1` to `42`, you get `43` back but that is a different value. `42` is
still `42`.

## The Flexibility of Meiosis

One of the advantages of the Meiosis pattern is its flexibility. Being able to use Immutable.js
with Meiosis is a good testament of that. You don't need to make any changes to the pattern,
even though Immutable.js works with its own objects instead of plain JavaScript objects.
Our [Meiosis Setup](The-Fundamental-Setup) does not change when using Immutable.js.

## Creating an Immutable Model

To create an Immutable model, we can use the `fromJS` function from our top-level `app`
component:

```javascript
const app = {
  model: () => Immutable.fromJS({
    entry: entry.model(),
    date: date.model(),
    temperature: {
      air: temperature.model("Air"),
      water: temperature.model("Water")
    },
    saved: ""
  }),
  //...
};
```

Having done that, every object in the model is now an Immutable object. In our views, we can
no longer read values from the model as plain JavaScript objects:

```html
<span>model.saved</span>
```

Instead, we need to use the `get` method:

```html
<span>{model.get("saved")}</span>
```

For nested properties such as `model.entry.value`, we use `getIn` with an array:

```javascript
model.getIn(["entry", "value"])
```

So, we need to go through the code and make sure that everywhere we read from the model, we
use `get` and `getIn` instead of the regular JavaScript object dot notation.

## Setting Values

To set values on an Immutable object -- getting back a different object, of course -- we can
use `set` and `setIn`:

```javascript
editEntryValue: value => update(model => model.set("value", value))

model.setIn(["entry", "value"], "")
```

Note that Immutable methods such as `set` are data-last but  _not_ curried, so we cannot use
the point-free form in this case.

```javascript
value => model.set("value", value)
// The code below won't work as the point-free form of the above.
model.set("value")
```

## Nesting Functions

For writing our nesting functions, we can use `updateIn`, which works similarly to Lodash's
`_.update`, Ramda's `R.over` combined with `R.lensPath`, and Partial Lenses' `L.modify`:

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => model.updateIn(path, modelUpdate));

const nestComponent = (create, update, path) => {
  const view = create(nest(update, path));
  return model => view(model.getIn(path));
};
```

[Here](https://codepen.io/foxdonut/pen/ybNaow?editors=0010) is the full code for this example.

## Principles / Takeaways

- Immutable.js provides many immutable persistent data structures.
- One advantage is that besides being immutable, model objects come with methods to perform model
updates.
- One drawback is that views and other code now need to use `.get` and `.getIn` to read data,
instead of the plain JavaScript object dot notation.

## Up Next

This concludes the model and nesting strategy part of the Meiosis tutorial. In the next part,
we look at [Routing](Routing).
