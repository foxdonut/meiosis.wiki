# Nesting Components

[So far](Separate-Updates-from-Actions), we've been using a single `updates` object and a single
`actions` object. We've been passing all of the model to every view function. This can be fine for
some applications, but we might like to make components more self-contained.

## Resources

- [screencast for this section](https://youtu.be/8bNIkIgzKqw)
[![screencast: Nesting Components](https://img.youtube.com/vi/8bNIkIgzKqw/0.jpg)](https://www.youtube.com/watch?v=8bNIkIgzKqw)
- [codepen for this section](https://codepen.io/foxdonut/pen/XMQJvv?editors=0010)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Components are just Functions

I use the term "components", which means so many, many different things to different people, contexts,
frameworks, and libraries.

I want to make it clear before going further that what I refer to in Meiosis as "components" are really just
_functions_. Simple functions, or functions that return other functions, but just functions nonetheless.

Nevertheless, I use "components" because "functions" is too generic. I call "components" the logical building
blocks that are assembled together to create a web application.

## Model

This is the model that we have been using:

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

We've been passing all of the model to the components -- which, so far, have been just the view functions.
Each one has to "know" where to look to find the data it needs. The entry component, although it only needs
`model.value`, has to refer to `model.entry.value`. Same for the date and temperature components.

This makes our components difficult to reuse. They are tied to a specific model structure.

## Updates and Actions

Similarly, we had a single `updates` object:

```javascript
const createUpdates = update => ({
  editEntryValue: value => update(model => {
    model.entry.value = value;
    return model;
  }),
  editDateValue: ...,
  increase: ...,
  save: ...
});
```

From which we created the single actions object:

```javascript
const createActions = updates => ({
  editEntryValue: updates.editEntryValue(evt.target.value),
  editDateValue: ...,
  increase: ...,
  save: ...
});
```

Then we passed all the actions to all the components. While each component only uses the actions that it
needs, it doesn't make the components self-contained. Further, the updates have the same issue of being
tied to a rigid model structure: the `editEntryValue` specifically updates `model.entry.value` instead of
just `model.value`.

## Creating Components

We now begin looking at creating self-contained, decoupled, reusable components. As with everything else
that we have discussed so far, there are different ways of achieving this goal.

Let's look at creating the `entry` component for the entry number:

```javascript
const entry = {
  model: () => ({
    value: ""
  }),

  view: (model, update) => {
    const updates = {
      editEntryValue: value => update(model => {
        model.value = value;
        return model;
      })
    };

    const actions = {
      editEntryValue: evt => updates.editEntryValue(evt.target.value)
    };

    return (
      <div>
        <span>Entry number:</span>
        <input type="text" size="2" value={model.value} onChange={actions.editEntryValue}/>
      </div>
    );
  }
};
```

Now, what we have here is a component that defines its own model, updates, actions, and view. For the most
part, this is the same code that we previously had, only rearranged. We took out the functions from the
`updates` and `actions` that had to do with the entry number and combined them into this `entry` component.
This makes the component more self-contained.

There is one key difference though. The `entry` component's model, view, and updates only deal with
`model.value`. The component is _not_ tied to `model.entry` or any other specific model structure. It is
only concerned with its own model, which just has a `value` property.

The components for the date and temperature are organized the same way. Here is the temperature component:

```javascript
const temperature = {
  model: () => ({
    value: 20,
    units: "C"
  }),

  view: (model, update) => {
    const updates = {
      increase: value => update(model => {
        model.value = model.value + value;
        return model;
      }),
      changeUnits: () => update(model => {
        if (model.units === "C") {
          model.units = "F";
          model.value = Math.round( model.value * 9 / 5 + 32 );
        }
        else {
          model.units = "C";
          model.value = Math.round( (model.value - 32) / 9 * 5 );
        }
        return model;
      })
    };

    const actions = {
      increase: value => evt => {
        evt.preventDefault();
        updates.increase(value);
      },
      changeUnits: evt => {
        evt.preventDefault();
        updates.changeUnits();
      }
    };

    return (
      <div>
        <span>Temperature: {model.value}&deg;{model.units} </span>
        <button className="btn btn-sm btn-default"
          onClick={actions.increase(1)}>Increase</button>{" "}
        <button className="btn btn-sm btn-default"
          onClick={actions.increase(-1)}>Decrease</button>{" "}
        <button className="btn btn-sm btn-info"
          onClick={actions.changeUnits}>Change Units</button>
      </div>
    );
  }
};
```

Again, the component manages its own model, updates, actions, and view. As a bonus, the component has
the added functionality of changing the temperature units between Celsius and Fahrenheit.

## Nesting Components

At this point, the components above each work with their own model. Of course, though, they can't
both use the same `model.value`. They need their own "subset" of the top-level model to work with,
both for displaying in the view and to issue model updates.

We need to "nest" these components within the top-level model and `update` stream. Our goal is to
continue having a _single_ top-level model and `update` stream, while allowing components to work
with their own subset of the model and not have any ties to "where" they are nested within the
top level.

### Assembling the Model

While components work with their own subset of the model, we still need to assemble the top-level
single root model. We'll do this in our `app` component:

```javascript
const app = {
  model: () => ({
    entry: entry.model(),
    date: date.model(),
    temperature: temperature.model(),
    saved: ""
  }),

  view: (model, update) => {
    //...
  }
};
```

This is where we assemble each component's model into a single model. As a parent component, `app`
decides "where" to nest each part (`model.entry`, `model.date`, and so on).

Then, the top-level initial model is simply:

```javascript
const initialModel = app.model();
```

The `app` component is also responsible for managing the nesting of its child components.

### Nesting the Model

Providing subsets of the model to child components is easy. The `app`'s view function gets the
top-level model, and simply passes subsets when calling the other components' view functions:

```javascript
const app = {
  model: ...,

  view: (model, update) => {
    //...

    return (
      <form>
        {entry.view(model.entry, ...)}
        {date.view(model.date, ...)}
        {temperature.view(model.temperature, ...)}
        <div>
          <button className="btn btn-primary"
            onClick={actions.save}>Save</button>
          <span>{model.saved}</span>
        </div>
      </form>
    );
  }
};
```

All we have to do is pass `model.entry` to `entry.view`, `model.date` to `date.view`, and so on.
Notice the `...` where the `update` callback belongs. We need to nest that too.

### Nesting Updates

Remember that updates are issued by components as a function that gets the current model and returns
the updated model. How do we nest updates so that components can update their subset of the model,
while resulting in a correctly updated top-level model?

What we want to do is "wrap" the model update function issued by the component so that it operates
on the subset of the model.

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => {
    model[path] = modelUpdate(model[path]);
    return model;
  });
```

Let's break this down. The `nest` function takes the `update` callback and a path. It returns a new
function that nested components will call as `update`. Then, `modelUpdate` is the function from the
nested component. We call the original `update` and give it a function that updates the model by
setting the property `path` to the result of calling the nested component's `modelUpdate` with the
model under `path`.

In case that wasn't clear, let's break it down some more. The temperature component increases its
value with this call to `update`:

```javascript
increase: value => update(model => {
  model.value = model.value + value;
  return model;
})
```

So the `modelUpdate` function that it passes to `update` is

```javascript
model => {
  model.value = model.value + value;
  return model;
}
```

Now, we are replacing `update` with a wrapped version for nesting. The function above is passed as
`modelUpdate` below:

```javascript
const nest = (update, path) => modelUpdate => ...
```

And the `path` for the temperature would be `temperature`, since that is where we nested the model
for the temperature component inside the top-level model:

```javascript
{
  entry: ...,
  date: ...,
  temperature: {
    value: 20,
    units: "C"
  },
  saved: ""
}
```

So we need to pass `model.temperature`. We achieve that when we call `modelUpdate(model[path])`:

```javascript
const nest = (update, path) => modelUpdate =>
  update(model => {
    model[path] = modelUpdate(model[path]); // <-----
    return model;
  });
```

Finally, we want to _set_ the result of the component's update back into the top-level model. That
is done by assigning the result to `model[path]`, and then we return the model.

### Limitations

At this point, our `nest` function is limited in that the path must be a single level, such as
`"entry"`, `"date"`, and so on. It cannot support nesting down more than one level, such as
`"temperature.air"` or `["temperature", "air"]` so that our model could have:

```javascript
{
  temperature: {
    air: ...,
    ...
  }
}
```

We'll be improving our `nest` function to support that in later sections. For now, I wanted to keep
it simple as an introduction to nesting components.

## Putting It All Together

Now that we have the `nest` function to pass nested update functions to components, we can put it
all together in our top-level `app` component:

```javascript
const app = {
  model: () => ({
    entry: entry.model(),
    date: date.model(),
    temperature: temperature.model(),
    saved: ""
  }),

  view: (model, update) => {
    const updates = {
      save: () => update(model => {
        model.saved = " Entry #" + model.entry.value +
          " on " + model.date.value + ":" +
          " Temperature: " + model.temperature.value + "\xB0" +
          model.temperature.units;

        model.entry.value = "";
        model.date.value = "";

        return model;
      })
    };

    const actions = {
      save: evt => {
        evt.preventDefault();
        updates.save();
      }
    };

    return (
      <form>
        {entry.view(model.entry, nest(update, "entry"))}
        {date.view(model.date, nest(update, "date"))}
        {temperature.view(model.temperature, nest(update, "temperature"))}
        <div>
          <button className="btn btn-primary"
            onClick={actions.save}>Save</button>
          <span>{model.saved}</span>
        </div>
      </form>
    );
  }
};
```

This is where we take the models of the components and assemble them into the top-level model. The
updates and actions work on the top-level model. The view calls each component's view function by
passing the nested model and nested update function:

```javascript
{entry.view(model.entry, nest(update, "entry"))}
{date.view(model.date, nest(update, "date"))}
{temperature.view(model.temperature, nest(update, "temperature"))}
```

Finally, our Meiosis setup code just uses `app.view` to render the view:

```javascript
models.map(model => ReactDOM.render(app.view(model, update), element));
```

We now have standalone components that are decoupled from the top-level model structure and manage
their own model, updates, and actions.

## Principles / Takeaways

- We can create standalone components by putting together their model, updates, actions, and view in
a single object.
- By using nesting, we can create components can focus on their own model and not be tied to a
specific parent model structure.
- Nesting involves two aspects:
  1. Passing the sub-model to the component's view function, and
  2. Passing a wrapped `update` function, using a `nest` utility, to the component as an update
  callback.

## Up Next

In the [next section](Reusing-Components), we'll look at how we can nest components using a path with
multiple levels (such as `temperature.air`). We'll also see how that enables us to reuse a component
multiple times in the same application.
