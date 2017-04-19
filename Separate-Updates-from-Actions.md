# Separating Updates from Actions

In this section, we'll look at separating the code that updates the model from the actions that are used by
the view.

## Resources

- [screencast for this section](https://youtu.be/z3GMUXy5ago)
[![screencast: The Fundamental Setup](https://img.youtube.com/vi/z3GMUXy5ago/0.jpg)](https://www.youtube.com/watch?v=z3GMUXy5ago)
- [codepen for this section](http://codepen.io/foxdonut/pen/GWeOpL?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

In the [Model, Actions, Views section](Model-Actions-Views), we created actions like so:

```javascript
const createActions = update => ({
  editEntryValue: evt => update(model => {
    model.entry.value = evt.target.value;
    return model;
  }),
  // ...
  save: evt => {
    evt.preventDefault();
    update(model => {
      model.saved = " Entry #" + model.entry.value +
        " on " + model.date.value + ":" +
        " Temperature: " + model.temperature.value + "\xB0" + model.temperature.units;

      model.entry.value = "";
      model.date.value = "";

      return model;
    });
  }
});
```

That's fine. But, we might like to separate the two concerns that are both included in the actions above:

- Dealing with browser events (`evt`)
- Performing the model updates.

In other words, we can decouple the model updates from the details of dealing with browser events. This will make
the model updates easier to reuse and test. Furthermore, actions can also perform other tasks, such as AJAX
requests, before calling model update functions.

## Updates

Let's create a separate function to create the updates:

```javascript
const createUpdates = update => ({
  editEntryValue: value => update(model => {
    model.entry.value = value;
    return model;
  }),
  editDateValue: value => update(model => {
    model.date.value = value;
    return model;
  }),
  increase: value => update(model => {
    model.temperature.value = model.temperature.value + value;
    return model;
  }),
  save: () => update(model => {
    model.saved = " Entry #" + model.entry.value +
      " on " + model.date.value + ":" +
      " Temperature: " + model.temperature.value + "\xB0" + model.temperature.units;

    model.entry.value = "";
    model.date.value = "";

    return model;
  })
});
```

This looks very similar to our previous function, except that it is not tied to browser events. The code focuses
only on performing model updates.

## Actions

Now, instead of using the `update` callback, the actions will use the functions on the `updates` object that we just
created:

```javascript
const createActions = updates => ({
  editEntryValue: evt => updates.editEntryValue(evt.target.value),
  editDateValue: evt => updates.editDateValue(evt.target.value),
  increase: value => evt => {
    evt.preventDefault();
    updates.increase(value);
  },
  save: evt => {
    evt.preventDefault();
    updates.save();
  }
});
```

Having extracted out the code that prepares model updates, the actions only have to handle the browser events and call
the functions on the `updates` object.

Our view functions don't need to change at all; they call functions on the actions as they did before.

In fact, the only change we need to make to the rest of the code is to pass the updates to the actions:

```javascript
const actions = createActions(createUpdates(update));
```

You can see the full code example and experiment with it on
[this codepen](http://codepen.io/foxdonut/pen/GWeOpL?editors=0010).

## Principles / Takeaways

- We can decouple the model update code from browser events by separating updates from actions.
- Advantage: the model update code is not tied to browser events, making the functions easier to reuse.
- Drawback: we have a bit more code from creating an updates object and an actions object.

## Up Next

In the next series, we'll look at an approach that makes components more self-contained and reusable. But before we
start on that, let's look at the [Meiosis Tracer](Using-the-Tracer).
