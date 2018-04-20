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

- [code for this section](http://plnkr.co/edit/4NpzEq?p=preview)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Setting Values with a Lens

To get started with Partial Lenses, we'll import its functions as `L`:

```javascript
import * as L from "partial.lenses";
```

To set a value on the model, we can use `L.set`:

```javascript
editDate: evt => update(model => L.set("date", evt.target.value, model))
```

As with Ramda, Partial Lenses' functions are curried and data last. We can reduce the above
using the point-free form:

```javascript
editDate: evt => update(L.set("date", evt.target.value))
```

Since `evt.target.value` is passed last in `L.set` and the result of that is passed to
`update`, we can use function composition:

```javascript
editDate: R.compose(update, L.set("date"), L.get(["target", "value"]))
```

Notice that we are using `compose` from Ramda. Partial Lenses is focused (no pun intended) on
lenses and other _optics_, and does not necessarily aim to replace all the general-purpose
functions provided by Ramda. It makes sense to use Partial Lenses combined with Ramda.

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

This concludes the model and nesting strategy part of the Meiosis tutorial. In the next part, we
look at [Routing](Routing).