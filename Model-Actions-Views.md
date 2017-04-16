# Model, Actions, Views

After looking at [the fundamental Meiosis setup](The-Fundamental-Setup), let's look at one way of structuring
code: with model, actions, and views.

We'll continue our simple Temperature example by adding a field to indicate an entry number, and another field for the
date. A Save button will record the data. To keep things simple, "recording" the data will only consist of showing a
confirmation message such as "Entry #1 on 2017-04-07: Temperature: 22°C".

## Resources

- screencast for this section (coming soon)
- [screencast for this section](https://youtu.be/XpR1Tb6lWQE)
[![screencast: The Fundamental Setup](https://img.youtube.com/vi/XpR1Tb6lWQE/0.jpg)](https://www.youtube.com/watch?v=XpR1Tb6lWQE)
- [codepen for this section](https://codepen.io/foxdonut/pen/QpojJg?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Model

Previously, the model was just a `value` property for the temperature. Now that we want to add other fields,
we'll need the model to have a little bit more structure. We'll need properties for each part, with nested properties.

Our top-level model now looks like this:

```javascript
const initialModel = {
  entry: {
    value: ""
  },
  date: {
    value: ""
  },
  temperature: {
    value: 20,
    units: "C"
  },
  saved: ""
};
```

We have a place for the entry, date, temperature, and the "saved" confirmation message.

## Top-level Actions

In our previous example, we created the function that updates the model (`increase`) directly in the view:

```javascript
const view = (model, update) => {
  const increase = () => update(model => {
    model.value = model.value + 1;
    return model;
  });

  return (
    <div>
      <span>Temperature: {model.value}&deg;C </span>
      <button className="btn btn-default"
        onClick={increase}>Increase</button>
    </div>
  );
};
```

Now, please keep in mind that there are different ways to structure code. In the next sections we will look
at a few options. Each has its advantages and drawbacks, and the "best" one depends on your application and
your preference. Remember that I am not advocating any specific structure. It's your choice! The good news is
that either way, it's nothing complicated -- we'll just be using functions.

In this section, we will look at defining the model in a single place, creating a single, top-level
"actions" object, and separate functions for views.

Here is the function that creates the actions:

```javascript
const createActions = update => ({
  editEntryValue: evt => update(model => {
    model.entry.value = evt.target.value;
    return model;
  }),
  editDateValue: evt => update(model => {
    model.date.value = evt.target.value;
    return model;
  }),
  increase: value => evt => {
    evt.preventDefault();
    update(model => {
      model.temperature.value = model.temperature.value + value;
      return model;
    });
  },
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

This function creates and returns an actions object, given the `update` callback. This is the same callback that we
previously used -- that is, the stream of model update functions.

We have actions to edit the entry and date values. We have our previous `increase` action to increase the
temperature value, and finally the `save` action which shows the confirmation value and clears out the
values.

As you can see, the actions are designed for convenient use by the views. If no parameters are needed, views can refer
to the action such as `onClick={actions.save}`. If the action needs a parameter, the view can pass it, for example
`onClick={increase(1)}`.

By doing this, we declutter the view code and extract out the functions that trigger model updates. By having a
top-level actions object, we keep all these functions together in a single place. As I've said, whether you consider
this a good thing or not is up to you. If you're thinking that you'd rather have actions contained within individual
components, don't worry, we'll be looking at that too.

## Views

The views are simple functions that receive the `model` and the `actions` object:

```javascript
const entry = (model, actions) => (
  <div>
    <span>Entry number:</span>
    <input type="text" size="2" value={model.entry.value}
      onChange={actions.editEntryValue}/>
  </div>
);

const date = (model, actions) => (
  <div>
    <span>Date:</span>
    <input type="text" size="10" value={model.date.value}
      onChange={actions.editDateValue}/>
  </div>
);

const temperature = (model, actions) => (
  <div>
    <span>Temperature: {model.temperature.value}&deg;C </span>
    <button className="btn btn-default"
      onClick={actions.increase(1)}>Increase</button>{" "}
    <button className="btn btn-default"
      onClick={actions.increase(-1)}>Decrease</button>
  </div>
);
```

You can see how extracting out the actions has simplified the view code. These functions simply render the view from
the model and trigger model updates by calling actions.

Our top level view function follows the same pattern, but it also refers to the other views. Rendering them is just
a matter of calling them - they are functions, after all.

```javascript
const app = (model, actions) => (
  <form>
    {entry(model, actions)}
    {date(model, actions)}
    {temperature(model, actions)}
    <div>
      <button className="btn btn-primary"
        onClick={actions.save}>Save</button>
      <span>{model.saved}</span>
    </div>
  </form>
);
```

## Meiosis Setup

Everything is ready for us to write the setup code. The only difference from what we previously had is that now, instead
of passing `(model, update)` to the top-level view function, we create the `actions` object by calling
`createUpdate(actions)`, and then we pass `(model, actions)` to the top-level view function:

```javascript
const update = flyd.stream();
const applyUpdate = (model, modelUpdate) => modelUpdate(model);
const models = flyd.scan(applyUpdate, initialModel, update);

const actions = createActions(update);
const element = document.getElementById("app");
models.map(model => ReactDOM.render(app(model, actions), element));
```

You can see the full code example and experiment with it on
[this codepen](https://codepen.io/foxdonut/pen/QpojJg?editors=0010).

## Principles / Takeaways

- We can simplify view code by separating out actions that trigger updates.
- What we are doing only involves structuring simple functions.
- At this point, each component gets passed the whole model and all the actions.
- Advantage: the code is simple: all actions in one place, model completely defined in one place.
- Drawback: less encapsulation: each component is just the view function, and is not self-contained.

## Up Next

In the next section, we'll look at [separating updates from actions](Separate-Updates-from-Actions).
