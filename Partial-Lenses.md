# Partial Lenses

We [previously](Ramda) looked at [Ramda](http://ramdajs.com) for writing code in functional
programming style. In doing so, we used [lenses](http://ramdajs.com/docs/#lens) to target a
property or path when updating the model. The
[Partial Lenses](https://github.com/calmm-js/partial.lenses) library provides a rich collection
of lenses, traversals, isomorphisms and abstractions called
[optics](https://github.com/calmm-js/partial.lenses#optics).

In this section, we'll use Partial Lenses for our model updating functions. Please note that our
code is relatively simple, so we're only scratching the surface of what Partial Lenses provides.

## Resources

- [screencast for this section](https://youtu.be/)
[![screencast: Partial Lenses](https://img.youtube.com/vi//0.jpg)](https://www.youtube.com/watch?v=)
- [codepen for this section](https://codepen.io/foxdonut/pen/ZKQrwb?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Setting Values with a Lens

To get started with Partial Lenses, we'll import its functions as `L`:

```javascript
import * as L from "partial.lenses";
```

To set a value on the model, we can use `L.set`:

```javascript
editEntryValue: value => update(model => L.set("value", value, model))
```

As with Ramda, Partial Lenses' functions are curried and data last. We can reduce the above
using the point-free form:

```javascript
editEntryValue: value => update(L.set("value", value))
```

Since `value` is passed last in `L.set("value", value)` and the result of that is passed to
`update`, we can use function composition:

```javascript
editEntryValue: R.compose(update, L.set("value"))
```

Notice that we are using `compose` from Ramda. Partial Lenses is focused (no pun intended) on
lenses and other _optics_, and does not necessarily aim to replace all the general-purpose
functions provided by Ramda. It makes sense to use Partial Lenses combined with Ramda.

When the property to set is more than one level down, make sure to pass an array to `L.set`.
For example, to reset the top-level model's `entry.value` and `date.value` to blank after saving,
we use:

```javascript
update(L.set(["entry", "value"], ""))
update(L.set(["date", "value"], ""))
```

## Updating Values with a Lens

The equivalent of Lodash's `_.update` and Ramda's `R.over` (combined with a lens such as
`R.lensProp`) is `L.modify`:

```javascript
increase: value => update(model => L.modify("value", R.add(value), model))

// Using point-free form
increase: value => update(L.modify("value", R.add(value)))

// Using function composition
increase: R.compose(update, L.modify("value"), R.add))
```

Using `L.modify` and function composition, we can write our nesting functions as follows:

```javascript
const nest = (update, path) => R.compose(update, L.modify(path));

const nestComponent = (create, update, path) => {
   const view = create(nest(update, path));

   // return model => view(L.get(path, model));
   return R.compose(view, L.get(path));
 };
```

As you can see, this is very similar to what we did with [Lodash-FP](Lodash-FP)
and [Ramda](Ramda).

## And Much More

Our needs for Meoisis are simple, so we only needed a small part of what Partial Lenses
provides. Feel free to [explore](https://calmm-js.github.io/partial.lenses/#tutorial)
Partial Lenses and discover the rich functionality that it provides. You can even experiment
with code directly in the
[Partial Lenses Playground](https://calmm-js.github.io/partial.lenses/playground.html).

## Principles / Takeaways

- Partial Lenses is a rich, powerful library for using lenses and other _optics_.
- Ramda has many general-purpose functions, and basic lens support.
- Partial Lenses has much richer lens support and does not necessarily aim to replace the
general-purpose functions provided by Ramda.
- Thus Ramda and Partial Lenses are not an either-or choice.

## Up Next

[Immutable.js](https://facebook.github.io/immutable-js/) is the model library we'll explore in the
[last section](Immutable) of this part of the Meiosis tutorial.
