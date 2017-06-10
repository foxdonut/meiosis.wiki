# Mithril Router

You can use your preferred routing library with Meiosis. In this section, we'll look at using
[Mithril](http://mithril.js.org) and its [router](https://mithril.js.org/route.html).

## Resources

- [screencast for this section](https://youtu.be/)
[![screencast: Mithril Router](https://img.youtube.com/vi//0.jpg)](https://www.youtube.com/watch?v=)
- [code for this section](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/part-05/05/)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## The Mithril Sweet Spot

There are [many virtual DOM libraries](https://vdom-benchmark.github.io/vdom-benchmark/) out there.
Meiosis is purposely flexible and decoupled such that it is easy to use with your preferred virtual
DOM library.

Mithril hits what I would call a "virtual DOM library sweet spot" in that it comes with `m.request`
for issuing AJAX requests, which is very likely to be useful when developing a web application.
It also comes with a router, `m.route`. Finally, it includes streams, with just about the same
API as Flyd streams, so it's ready to use with Meiosis. I say "sweet spot" because Mithril includes
just enough and not too much.

## Using Mithril Router with Meiosis

That being said, Mithril's router, at the time of this writing, is strongly coupled to rendering.
This makes it difficult to use with Meiosis, because the router expects to render Mithril
components instead of just letting you decide what to do when the route changes occur.

Further, Mithril's router does not support optional parameters such as `/coffee/:id?`. It also
does not support children routes, as we saw in the [previous section](Universal-Router) using
[Universal Router](https://www.kriasoft.com/universal-router/).

Nevertheless, it's worth looking at how to use Mithril's router with Meiosis since the above
may not be of concern to you, and you might like not having to add a router library dependency
to your project if you are already using Mithril.

Finally, note that you can of course use Mithril _and_ another router; see
[this example](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/part-05/04)
which uses Mithril and Universal Router.

## Meiosis Setup with Mithril

Using Mithril with Meiosis looks very much like the setup we had for React. The only difference
is that we use Mithril [streams](https://mithril.js.org/stream.html) since they come with
Mithril, and we use `m.render` instead of `ReactDOM.render`:

`index.js`
```javascript
import m from "mithril";
import stream from "mithril/stream";

import { app } from "./app";

// Meiosis Setup
const initialModel = app.model();
const update = stream();
const applyUpdate = (model, modelUpdate) => modelUpdate(model);
const models = stream.scan(applyUpdate, initialModel, update);

// Rendering
const element = document.getElementById("app");
const view = app.create(update);
models.map(model => m.render(element, view(model)));
```

Now, it's just a matter of returning Mithril views, either using `m()`, or JSX configured to use
`m()` instead of React.

## Stubbing Out m.route

Normally, using `m.route` looks like this:

```javascript
m.route(element, "/", {
  "/": HomeComponent,
  "/coffee/:id": CoffeeComponent,
  "/books/:id": {
    onmatch: params => { /* do something with params */ },
    render: () => m("div", "Books")
  }
})
```

`m.route` expects to render into the DOM `element`. When the route changes, the component that
corresponds to the route (`HomeComponent`, `CoffeeComponent`) is used to render the view. You
can also use a [RouteResolver](https://mithril.js.org/route.html#routeresolver) object with
`onmatch` and `render` properties.

The problem is that we want to take care of rendering ourselves with our Meiosis setup. We want
`m.route` to _just_ do the routing.

One workaround is to stub out a dummy element and pass it to `m.route`, and use RouteResolvers
for which `onmatch` is the function that we use to react to route changes, while `render` is
a dummy function that returns `null`:

`router.js`
```javascript
export const createRouter = update => {
  m.route.prefix("#");

  const noRender = () => null;

  const createRouteResolver = component => ({
    onmatch: params => component.display(update, params),
    render: noRender
  });

  const stub = document.createElement("div");

  const routes = {
    "/": home,
    "/coffee": coffee,
    "/coffee/:id": coffee,
    "/books": books,
    "/books/:id": bookSummary,
    "/books/:id/details": bookDetails
  };

  const routeResolvers = Object.keys(routes).reduce((acc, next) => {
    acc[next] = createRouteResolver(routes[next]);
    return acc;
  }, {});

  m.route(stub, "/", routeResolvers);

  // ...
};
```

The `createRouteResolver` function takes a component and returns a RouteResolver with an
`onmatch` function that will call the component's `display` function to navigate to that page
when the route changes. To satisfy Mithril, the RouteResolver also has a `render` function
present. It simply returns `null`.

Using `createRouteResolver`, we can easily create the `routeResolvers` object from our simple
`routes` to associate each route to the corresponding RouteResolver. Notice that `routes` is
the same as the one we used with [url-mapper](https://github.com/cerebral/url-mapper), except
that we have to specify `/coffee` and `/coffee/:id` separately since Mithril's router does not
support optional parameters.

Finally, we call `m.route` with a dummy DOM element, the default route, and our route resolvers.
Now, route changes will navigate to the corresponding page by calling `component.display` and
using our Meiosis setup. `m.route` will just render nothing into the dummy DOM element.

## Route Sync

Remember that we kept [routes in sync](Route-Sync) when navigating to a page using a button
instead of a link. We can do that here as well. Mithril's router does not include a function
for converting `/coffee/:id` and `{ id: "abc" }` to `/coffee/abc`, so we have to do that by
ourselves. One simple way is to use the
[path-to-regexp](https://github.com/pillarjs/path-to-regexp) library:

`router.js`
```javascript
const routeMap = Object.keys(routes).reduce((acc, next) => {
  acc[routes[next].page.id] = next;
  return acc;
}, {});

const routeSync = model => {
  const segment = routeMap[model.page.id] || "/";
  const route = pathToRegexp.compile(segment)(model.params || {});
  if (document.location.hash.substring(1) !== route) {
    window.history.pushState({}, "", "#" + route);
  }
};
```

The `routeMap` is the same function as we had before. To produce the route, we're using
`pathToRegexp.compile` to compile the route and then calling the resulting function with
the parameters to obtain the final route. As before, we then synchronize route by setting
the browser's location hash.

Finally, we use `routeSync` in our top-level code:

`index.js`
```javascript
// Router
const router = createRouter(update);
// Route sync
models.map(router.routeSync);
```

One detail to notice is that Mithril automatically parses the initial route, so we don't have
to do that ourselves on application startup.

## Principles / Takeaways

- Mithril comes with streams, AJAX requests, and a router.
- Like Flyd, Mithril streams are a perfect fit for Meiosis.
- With some workarounds, you can use Mithril's router with Meiosis.
- You can also easily use Mithril with another routing library of your choice.
