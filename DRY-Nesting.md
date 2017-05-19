# DRY Nesting

In the [previous section](Assembling-Components), we separated out component initialization code from
the view function. Now, let's eliminate the duplication of specifying the nesting path twice.

## Resources

- [screencast for this section](https://youtu.be/0f2bFAcol4k)
[![screencast: DRY Nesting](https://img.youtube.com/vi/0f2bFAcol4k/0.jpg)](https://www.youtube.com/watch?v=0f2bFAcol4k)
- [codepen for this section](https://codepen.io/foxdonut/pen/LyNWpM?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Don't Repeat Yourself

_Don't Repeat Yourself_, or _DRY_, is the idea of not having to repeat code that needs to match. When
creating the component, `component.create(nest(update, "some.path"))` and calling the component,
`component(model.some.path)`, we have to repeat ourselves, and we have to make sure that we specify
the _same_ path. A path mismatch will lead to bugs!

## Nesting Component Creation

Remember our `nest` function:

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => _.update(model, path, modelUpdate));
```

The nest function itself is fine. What we'll do is wrap the component creation function.
Our component `create` function returns the view as a function of the model:

```javascript
const temperature = {
  create: update => {
    const updates = {
      ...
    };
    const actions = {
      ...
    };
    return model => (
      // view
    );
  }
};
```

We'll wrap the returned view function to use the same nesting path, and we won't have to specify
the path again when calling the view. To do so, we'll create a `nestComponent` function:

```javascript
const nestComponent = (create, update, path) => {
  const view = create(nest(update, path));
  return model => view(_.get(model, path));
};
```

This function takes the component's `create` function as a parameter, along with the `update`
callback and the nesting path. Then, we call the `create` function with `nest`, as we did
before, and get the component's view function. Finally, we _wrap_ the view function and call
it by passing the nested model, which we obtain using `_.get(model, path)`.

## Creating Nested Components

Now, instead of calling

```javascript
const components = {
  temperature: {
    air: temperature.create(nest(update, "temperature.air"))
  }
};
```

we use

```javascript
const components = {
  temperature: {
    air: nestComponent(temperature.create, update, "temperature.air")
  }
};
```

## Using Nested Components

Having done that, we can replace

```javascript
return model => (
  <form>
    {components.temperature.air(model.temperature.air)}
  </form>
);
```

with

```javascript
return model => (
  <form>
    {components.temperature.air(model)}
  </form>
);
```

Notice that we can now just pass `model` when calling the component. You can see the full example
in the [codepen for this section](https://codepen.io/foxdonut/pen/LyNWpM?editors=0010).

## Principles / Takeaways

- It's _still_ easy to restructure code because we are just using functions.
- In this way, we are specifying the nesting path only when creating the component.
- When we call the component in the view, we can just pass `model`.

## Up Next

This completes the part of Meiosis covering components. In the next part, we'll look at alternative
strategies for nesting models: [Lodash FP](https://github.com/lodash/lodash/wiki/FP-Guide),
[Ramda](http://ramdajs.com), [partial.lenses](https://github.com/calmm-js/partial.lenses), and
[Immutable](https://facebook.github.io/immutable-js/).
