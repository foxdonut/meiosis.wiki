# Reusing Components

Now that we have [components](Components), let's look at how we can make components
reusable by having multiple instances within the same top-level model.

## Resources

- [code for this section](http://plnkr.co/edit/riDzbt?p=preview)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Multiple Component Instances

Let's say we'd like to reuse the temperature component from our [previous example](Components) twice
on the same page: once for air and once for water temperature. We'd like each component to keep
managing its own model, but at the same time we want a single top-level model.

Here is our app which contains two instances of the temperature component:

```javascript
export const createApp = update => {
  const components = {
    air: createTemperature(nest(update, "air")),
    water: createTemperature(nest(update, "water"))
  };

  return {
    model: () => ({
      air: components.air.model(),
      water: components.water.model()
    }),
    view: createView(components)
  };
};
```

We've created two instances of the temperature component. However, we did not pass the `update` function
directly to `createTemperature`; instead, we passed a _nested_ `update` function, once for air and once for water.

Also notice that our app's initial model has each component's model within the top-level, one at `air` and one at `water`.

Finally, we pass our components to the view so that it can render them.

## Nesting Function

The question is, what is `nest` and how do we write this function so that we nest `update` with a path?

That is the beauty of the Meiosis pattern: because we are passing _functions_ to `update`, and because
these are functions that get the latest model and return the updated model, it's straightforward to
write a `nest` function:

```javascript
export const nest = (update, path) =>
  modelUpdate => update(model => {
    model[path] = modelUpdate(model[path]);
    return model;
  });
```

What `nest` does is return a function that wraps `update`. It takes the incoming `modelUpdate` and
calls the original `update` by passing `model[path]` to `modelUpdate` and assigning the result back
to `model[path]`.

For example, if the incoming `modelUpdate` is the function that increases the `value` of the
temperature:

```javascript
const modelUpdate = model => {
  model.value = model.value + amount;
  return model;
};
```

Then `nest(update, "air")` will nest the update at the `"air"` property of the top-level model:

```javascript
update(model => {
  model["air"] = modelUpdate(model["air"]);
  return model;
});
```

We are ready to render the components in the view.

## The View

Having created our components containing temperature instances for air and water, we can pass them
to the view and render them:

```javascript
export const createView = components => model => (
  <div>
    <h4>App</h4>
    {components.air.view(model.air)}
    {components.water.view(model.water)}
  </div>
);
```

Notice that when calling `view()`, we pass each instance the corresponding submodel, i.e. `model.air`
and `model.water`.

## Principles / Takeaways

- Reusing components is simply a matter of nesting instances at different paths within the
top-level model.
- We did not need to change the original component. Components can continue to work with just their
own model, without being aware of where they are nested.
- Our top-level model is still the single source of truth.

## Up Next

Our nesting works fine, but there is a lot of repetition of the `air` and `water` paths in our code.
Next, we'll look at how to [eliminate this path repetition](Eliminating-Path-Repetition).
