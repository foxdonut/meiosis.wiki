# Nesting Components

So far, we've been using a single `updates` object and a single `actions` object. We've been passing all of
the model to every view function. This can be fine for some applications, but we might like to make
components more self-contained.

## Resources

- [screencast for this section](https://youtu.be/8bNIkIgzKqw)
[![screencast: The Fundamental Setup](https://img.youtube.com/vi/8bNIkIgzKqw/0.jpg)](https://www.youtube.com/watch?v=8bNIkIgzKqw)
- [codepen for this section](https://codepen.io/foxdonut/pen/?editors=0010)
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
        <input type="text" size="2" value={model.value}
          onChange={actions.editEntryValue}/>
      </div>
    );
  }
};
```

Now, what we have here is a component that defines its own model, updates, actions, and view. For the most
part, this is the same code that we previously had, only rearranged. We took out the functions from the
`updates` and `actions` that had to do with the entry number and combined them into this `entry` component.

There is one key difference though. The `entry` component's model, view, and updates only deal with
`model.value`. The component is _not_ tied to `model.entry` or any other specific model structure. It is
only concerned with its own model, which just has a `value` property.

