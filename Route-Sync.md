# Route Sync

We set up a router and converted links to use routes in the [previous section](Adding-Routes).
However, navigating to a page with a button does not reflect the corresponding route in the
browser's location bar. We'll look at how to fix this so that the routes are always in sync.

## Resources

- [screencast for this section](https://youtu.be/)
[![screencast: Route Sync](https://img.youtube.com/vi//0.jpg)](https://www.youtube.com/watch?v=)
- [code for this section](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/part-05/03/)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

`router.js`
```javascript
export const createRouter = update => {
  const urlMapper = Mapper();

  const routes = {
    "/": home,
    "/coffee/:id?": coffee,
    "/books": books,
    "/books/:id": bookSummary,
    "/books/:id/details": bookDetails
  };

  (...)

  const routeMap = Object.keys(routes).reduce((acc, next) => {
    acc[routes[next].page.id] = next;
    return acc;
  }, {});

  const routeSync = model => {
    const segment = routeMap[model.page.id] || "/";
    const route = urlMapper.stringify(segment, model.params || {});
    if (document.location.hash.substring(1) !== route) {
      window.history.pushState({}, "", "#" + route);
    }
  };

  return { resolveRoute, routeSync };
};
```

`index.js`
```javascript
const router = createRouter(update);
// Resolve initial route
router.resolveRoute();
// Route sync
models.map(router.routeSync);
```

## Principles / Takeaways

- With each page having an id, we can build a reverse lookup map from our routes.
- To keep routes in sync, we look up the route for the current page id.
- Combined with the current params, we can produce the current hash string, and set it on the
browser's location bar if it is not in sync.
- We can run our route sync function on every model change by mapping the function on the
stream of models.

## Up Next

We've been using url-mapper in this example. In the [next section](Universal-Router)
