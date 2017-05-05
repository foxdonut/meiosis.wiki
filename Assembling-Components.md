# Assembling Components

[Previously](Reusing-Components), we improved our nesting function to be able to reuse components
and nest their models at different levels within the top-level model. In this section, we'll look
at slightly changing how we organize components so that we run initializing code just once instead
of on every re-render.

## Resources

- [screencast for this section](https://youtu.be/kfLE_K_BjIY)
[![screencast: Assembling Components](https://img.youtube.com/vi/kfLE_K_BjIY/0.jpg)](https://www.youtube.com/watch?v=kfLE_K_BjIY)
- [codepen for this section](https://codepen.io/foxdonut/pen/dvLMPO?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Separating Out Initialization Code

So far, our component code was organized as follows:

```javascript
const temperature = {
  model: () => ({
    ...
  }),
  view: (model, update) => {
    const updates = {
      ...
    };
    const actions = {
      ...
    };
    return (
      // view
    );
  }
}
```

The problem we want to solve here is that the code that creates the `updates` and `actions` objects
is executed every time the `view` function is called, which is on each re-render of the component.
This may not be a performance issue if this code does not take significant time to run, but it's
easy to organize this code differently to separate out the initialization code.

We'll place the code that creates the `updates` and `actions` object in a `create` function that
only takes the `update` callback as a parameter. Then, the `create` function returns the view as
a function of `model`:

```javascript
const temperature = {
  model: () => ({
    ...
  }),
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

## Using the new structure

To use our newly-structured components, we just need to call `create(update)` and use the returned
instance as the `view(model)` function:

```javascript
const components = {
  temperature: {
    air: temperature.create(nest(update, "temperature.air"))
  }
};

return model => (
  <form>
    {components.temperature.air(model.temperature.air)}
  </form>
);
```

Now, the initialization code runs only once, and the view is a function of just the model.
Have a look at the [codepen for this section](https://codepen.io/foxdonut/pen/dvLMPO?editors=0010)
to see the full example.

## Principles / Takeaways

- It's easy to restructure code because we are just using functions.
- In this way, we are creating components and using the instances as view functions.

## Up Next

[Next](DRY-Nesting), we'll look at eliminating the duplication of specifying the nesting path both
when creating the component, `component.create(nest(update, "some.path"))` and calling the component,
`component(model.some.path)`.
