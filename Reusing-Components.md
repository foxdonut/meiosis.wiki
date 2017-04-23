# Reusing Components

Now that we have [nested components](Nesting-Components), let's look at how we can make components
reusable at multiple levels down within the top-level model.

## Resources

- [screencast for this section](https://youtu.be/c2tzny0-ADM)
[![screencast: Nesting Components](https://img.youtube.com/vi/c2tzny0-ADM/0.jpg)](https://www.youtube.com/watch?v=c2tzny0-ADM)
- [codepen for this section](https://codepen.io/foxdonut/pen/KWYVVy?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Nesting Function

Previously, our nesting function used a plain property access to pass the nested model down to the
component, and to assign the updated nested model back into the top-level model:

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => {
    model[path] = modelUpdate(model[path]);
    return model;
  });
```

What we'd like to do is support nesting with a multi-level path, such as `"temperature.air"` or
`["temperature", "air"]`. That way, we could nest components anywhere within the top-level model,
such as:

```javascript
{
  temperature: {
    air: ...
  }
}
```

We _could_ write some code to support this, but why reinvent the wheel? There are already some really
good existing libraries for doing this sort of thing (and more). Now, if you are in a situation where
you want to minimize the number of dependencies in your project, you could of course write your own
code to support nesting at multiple levels. Like everything else with Meiosis -- it's your choice.

Here, we'll use [Lodash](https://lodash.com). In the next part of the Meiosis series, we'll look at
other options, including [Ramda](http://ramdajs.com),
[Immutable](https://facebook.github.io/immutable-js/), and
[partial.lenses](https://github.com/calmm-js/partial.lenses).

Having loaded Lodash into our code example, we can now use its
[set](https://lodash.com/docs/4.17.4#set) and [get](https://lodash.com/docs/4.17.4#get) methods to
improve our `nest` utility function:

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => _.set(model, path, modelUpdate(_.get(model, path))));
```

This sets the model at `path` with the result of calling `modelUpdate` with the submodel at `path`.
Now, because Lodash supports this, we can use `nest` with paths of multiple levels, either with a string
such as `"temperature.air"`, or with an array such as `["temperature", "air"]`.

It turns out that Lodash has a method for setting an object at `path` with the result of calling a
function with the submodel at `path`: [_.update](https://lodash.com/docs/4.17.4#update). Our `nest`
function becomes:

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => _.update(model, path, modelUpdate));
```

## Reusing the Temperature Component

With our improved `nest` function, let's reuse the temperature component, using the same component
to have both an "air" and a "water" temperature.

We'll nest the temperatures within the top-level model like so:

```javascript
const app = {
  model: () => ({
    entry: entry.model(),
    date: date.model(),
    temperature: {
      air: temperature.model("Air"),
      water: temperature.model("Water")
    },
    saved: ""
  }),
  ...
};
```

We don't really need to make any changes to the temperature component to reuse it multiple times.
Each "instance" has its own model, and we nest the instances at different paths within the top-level
model.

However, to improve the temperature component, we're adding a label so that we can see the difference
between the instances. Notice that we've passed the label when calling `temperature.model`. Components
managing their own models can, of course, accept parameters to initialize the model, and that's what
we'll do in the temperature component:

```javascript
const temperature = {
  model: label => ({
    label,
    value: 20,
    units: "C"
  }),
  ...
};
```

Then, we'll just use the label in the view:

```javascript
<span>{model.label} Temperature: {model.value}&deg;{model.units} </span>
```

Our temperature component is ready to be used.

> Mind you, we _could_ have reused the temperature component with our previous `nest` function, only
that we would have to stick to just one-level paths in our model, such as
```javascript
{
  airTemperature: ...,
  waterTemperature: ...
}
```
> I just want to make it clear that multiple levels of nesting are not _required_ to reuse components.
But, as an application grows larger, it's much nicer to organize the model with different levels of
nesting.

## Displaying Multiple Component Instances

To display both the "air" and the "water" temperature, we simply have to add them to the app view,
with the appropriate nesting paths:

```javascript
{temperature.view(model.temperature.air, nest(update, "temperature.air"))}
{temperature.view(model.temperature.water, nest(update, ["temperature", "water"]))}
```

I'm demonstrating the option of either using a path with the dot notation, `"temperature.air"`, or
with an array, `["temperature", "water"]`. Normally, we'd just use one or the other consistently.

## Other Niceties

Since we are using Lodash, we can choose to make some of our model update functions a little nicer.
For example, instead of

```javascript
editEntryValue: value => update(model => {
  model.value = value;
  return model;
})
```

we can write


```javascript
editEntryValue: value => update(model => _.set(model, "value", value))
```

Same for the `editDateValue` function. We can also change the function that increases the
temperature value:

```javascript
increase: value => update(model => {
  model.value = model.value + value;
  return model;
}),
```

In this case, we are not just setting the value to a constant; we are _modifying_ it by
increasing the current value by an amount. As we saw earlier, Lodash has an
[_.update](https://lodash.com/docs/4.17.4#update) function which is similar to `_.set`,
but sets the value using a function that automatically gets passed the current value of
the property. So, instead of

```javascript
increase: value => update(model => _.set(model, "value", _.get(model, "value") + value))
```

we can write

```javascript
increase: value => update(model => _.update(model, "value", _.partial(_.add, value)))
```

We wouldn't even have to use [_.partial](https://lodash.com/docs/4.17.4#partial)
if we switched to the [FP version of Lodash](https://github.com/lodash/lodash/wiki/FP-Guide).
We'll explore Lodash FP in the next part of Meiosis.
We will also be looking at [Ramda](http://ramdajs.com),
[Immutable](https://facebook.github.io/immutable-js/), and
[partial.lenses](https://github.com/calmm-js/partial.lenses).

## Principles / Takeaways

- We can use a library such as Lodash to write a `nest` function that supports paths that are
more than one level deep. We can also write nicer model update functions.
- Components can accept parameters to their model functions to customize initialization.
- Reusing components is simply a matter of nesting instances at different paths within the
top-level model.

## Up Next

In the [next section](Assembling-Components), we'll look at changing how we assemble components,
so that we run the initialization code just once, instead of every time the view is re-rendered.
