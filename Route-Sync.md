# Route Sync

We set up a router and converted links to use routes in the [previous section](Adding-Routes).
However, navigating to a page with a button does not reflect the corresponding route in the
browser's location bar. We'll look at how to fix this so that the routes are always in sync.

## Resources

- [screencast for this section](https://youtu.be/Oh_JUo1ZPtM)
[![screencast: Route Sync](https://img.youtube.com/vi/Oh_JUo1ZPtM/0.jpg)](https://www.youtube.com/watch?v=Oh_JUo1ZPtM)
- [code for this section](http://plnkr.co/edit/LDYWO2?p=preview)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Reverse Route Lookup

To keep routes in sync, we need to match up the current page id with its corresponding route.
Then, we can produce the final route -- that is, the route `/books/:id` + parameters `{ id: 42 }`
to obtain `/books/42` -- and compare it to the browser's location bar. If they don't match, we
set the browser's location bar to the correct route.

Here are the routes that we have in our example:

`router.js`
```javascript
const routes = {
  "/": home,
  "/coffee/:id?": coffee,
  "/books": books,
  "/books/:id": bookSummary,
  "/books/:id/details": bookDetails
};
```

Each route maps to a component, which has a page id. We can build a `routeMap` to look up a
route from a page id by using `reduce`:

`router.js`
```javascript
const routeMap = Object.keys(routes).reduce((acc, next) => {
  acc[routes[next].page.id] = next;
  return acc;
}, {});
```

We're starting with an empty object, `{}`, and going through the routes. For each route, we
associate the corresponding page id to the route. We can then find the route for a page id
simply by calling `routeMap[pageId]`.

## Route Sync Function

With that in hand, we can write a function `routeSync` to synchronize the route in the browser's
location bar with the route that corresponds to the current page:

`router.js`
```javascript
const routeSync = model => {
  const segment = routeMap[model.page.id] || "/";
  const route = urlMapper.stringify(segment, model.params || {});
  if (document.location.hash.substring(1) !== route) {
    window.history.pushState({}, "", "#" + route);
  }
};
```

As you can see, `url-mapper` provides `urlMapper.stringify` to produce a final route from a route
pattern and parameters. Using that to compute the route, we can compare it to the browser's
location bar using `document.location.hash` and calling `.substring(1)` to get the part after the
hash `#`. Finally, if there is a mismatch, we can synchronize the route by calling
`window.history.pushState` and passing the route, making sure to put the hash `#` in front of the
route.

## Calling the Route Sync Function

The last step is to call `routeSync` every time a new model comes in. This is easy to do since
we have a stream of models -- we can just call `.map`:

`index.js`
```javascript
const router = createRouter(update);
// Resolve initial route
router.resolveRoute();
// Route sync
models.map(router.routeSync);
```

Now, every time the model is updated, our `routeSync` function will be called and it will make
sure to synchronize the browser's location bar.

## Principles / Takeaways

- With each page having an id, we can build a reverse lookup map from our routes.
- To keep routes in sync, we look up the route for the current page id.
- Combined with the current params, we can produce the current hash string, and set it on the
browser's location bar if it is not in sync.
- We can run our route sync function on every model change by mapping the function on the
stream of models.

## Up Next

We've been using url-mapper in this example. In the [next section](Universal-Router) we'll try
out another library, [universal-router](https://www.kriasoft.com/universal-router/).
