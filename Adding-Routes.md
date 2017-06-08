# Adding Routes

Building on our [page navigation](Page-Navigation) example, we'll add routes to the tabs and links.
We'll create a router that responds to route changes and that calls the same functions that are
used by the buttons. This demonstrates how to reuse the same code whether it is triggered by a
route change or an event.

## Resources

- [screencast for this section](https://youtu.be/EIt3a9Yb_50)
[![screencast: Adding Routes](https://img.youtube.com/vi/EIt3a9Yb_50/0.jpg)](https://www.youtube.com/watch?v=EIt3a9Yb_50)
- [code for this section](http://plnkr.co/edit/ymY274?p=preview)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## Creating the Router

There are many routing libraries out there, and you are free to use the one that best suits your
preference. Here, we'll use [url-mapper](https://github.com/cerebral/url-mapper). It's easy to
set up, and, because it leverages [path-to-regexp](https://github.com/pillarjs/path-to-regexp),
it supports widely common route patterns, such as `/:id` for parameters and `/:id?` for
optional parameters.

In a [later section](Universal-Router), we'll also look at another routing library,
[universal-router](https://github.com/kriasoft/universal-router).

The routes that we'll set up are as follows:

- `/` for the home page
- `/coffee` for the coffee page
- `/coffee/:id?` for the coffee page with an _optional_ coffee id
- `/books` for the books page
- `/books/:id` for the book summary page with a book id
- `/books/:id/details` for the book details page with a book id.

Here is our router:

`router.js`
```javascript
import Mapper from "url-mapper";

import { home } from "./home";
import { coffee } from "./coffee";
import { books } from "./books";
import { bookSummary } from "./bookSummary";
import { bookDetails } from "./bookDetails";

export const createRouter = update => {
  const urlMapper = Mapper();

  const routes = {
    "/": home,
    "/coffee/:id?": coffee,
    "/books": books,
    "/books/:id": bookSummary,
    "/books/:id/details": bookDetails
  };

  const resolveRoute = () => {
    const route = document.location.hash.substring(1);
    const resolved = urlMapper.map(route, routes);
    if (resolved) {
      const page = resolved.match;
      page.display(update, resolved.values);
    }
  };

  window.onpopstate = resolveRoute;

  return { resolveRoute };
};
```

With `url-mapper`, routes are defined with a plain object that maps route patterns to anything
you want. Here, we're mapping to the pages of our example application. That way, we obtain the
page component that matches the route, and we can navigate to the target using the component's
`display` function. This is done in the `resolveRoute` function, above. Notice that we're also
passing the route parameters, if any, when calling the component's `display` function.

Also, we're using the browser's hash for routes. In a URL such as
`http://localhost:3000/examples/wiki/part-05/index-02.html#/coffee`, the hash is
`#/coffee`. We use `document.location.hash` to obtain the hash, then call
`.substring(1)` to take the hash out and get `/coffee` as the route to pass to the router.
That way, we can decide to use another prefix, such as `#!`, or no prefix at all if the
browser supports it, and we only have to make changes in one place.

Finally, to trigger `resolveRoute` when the route changes, we attach the function to the
`window.onpopstate` event.

## Using the Router

To use the router, all we have to do is import it in our top-level file, and pass it the
`update` callback:

`index.js`
```javascript
import { createRouter } from "./router";

// Router
const router = createRouter(update);
// Resolve initial route
router.resolveRoute();
```

Notice that we're also calling the router's `resolveRoute` function to resolve the initial
route. This allows the user to go directly to a page by pasting the URL in the browser's
location bar.

## Adding Routes

Now that our router is set up, we can use routes to navigate to pages with simple `href`
attributes such as `href="#/coffee"`.

In our top-level view function, we render the tabs as a nav bar. Previously, we had:

`app.jsx`
```html
<nav className="navbar navbar-default">
  <ul className="nav navbar-nav">
    <li className={isActive(home.page.id)}>
      <a href="#" onClick={() => home.display(update)}>Home</a>
    </li>
    <li className={isActive(coffee.page.id)}>
      <a href="#" onClick={() => coffee.display(update, {})}>Coffee</a>
    </li>
    <li className={isActive(books.page.id)}>
      <a href="#" onClick={() => books.display(update, {})}>Books</a>
    </li>
  </ul>
</nav>
```

To use routes, all we have to do is remove the `onClick` attribute and change the `href`
to each route:

`app.jsx`
```html
<nav className="navbar navbar-default">
  <ul className="nav navbar-nav">
    <li className={isActive(home.page.id)}>
      <a href="#/">Home</a>
    </li>
    <li className={isActive(coffee.page.id)}>
      <a href="#/coffee">Coffee</a>
    </li>
    <li className={isActive(books.page.id)}>
      <a href="#/books">Books</a>
    </li>
  </ul>
</nav>
```

Similarly, we change the other links:

`coffee.jsx`
```html
<a href={"#/coffee/" + coffee.id}>{coffee.description}</a>
```

`books.jsx`
```html
{model.books.map(book =>
  <li key={book.id}>
    <a href={"#/books/" + book.id}>{book.title}</a>
    ...
  </li>
)}
```

`bookSummary.jsx`
```html
<a href={"#/books/" + model.params.id + "/details"}>View details</a>
```

Now, clicking on the links triggers a route change, and our router resolves the corresponding
page component and calls its `display` function. The buttons use `onClick` to respond to
events and also call the `display` function. We are now able to navigate to pages in the same
way, whether it is with a route or with an event.

## Principles / Takeaways

- We can use any suitable routing library to create a router.
- The router responds to route changes and calls a function on the corresponding component.
This is the same function that is called when an event is triggered.
- By doing this, we make using links or buttons interchangeable.
- We create a function to resolve a route, which is called both when the browser's location
changes, and when we initialize the application to resolve the first route.

## Up Next

Right now, navigating to a page with a button works, but the browser's location bar does not
reflect the corresponding route. That is, if you click on the link to go to the Coffee page,
but then click the button (not the link) to go to the Books page, the hash still shows
`#/coffee` when it should show `#/books`. In the [next section](Route-Sync), we'll look at
how to fix this so that the routes are always in sync.
