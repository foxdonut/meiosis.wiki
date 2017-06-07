# Page Navigation

In this part of the Meiosis tutorial, we will look at routing. We'll use a simple page
navigation example. In this section, we'll begin by looking at how to navigate from one page to
another, without using any routes. Adding routes will come in the [next section](Adding-Routes).

## Resources

- [screencast for this section](https://youtu.be/https://youtu.be/AbqPpAwGbRs)
[![screencast: Page Navigation](https://img.youtube.com/vi/https://youtu.be/AbqPpAwGbRs/0.jpg)](https://www.youtube.com/watch?v=https://youtu.be/AbqPpAwGbRs)
- [code for this section](http://plnkr.co/edit/sqNWoO?p=preview)
- [code for all wiki examples](https://github.com/foxdonut/meiosis-examples/tree/master/examples/wiki/)

## The Example

The example we'll use for this part of the tutorial is a simple application with page navigation,
shown below.

[[https://raw.githubusercontent.com/foxdonut/meiosis/master/images/page-navigation-01.png|alt=PageNavigation]]
[[https://raw.githubusercontent.com/foxdonut/meiosis/master/images/page-navigation-02.gif|alt=PageNavigation]]

There are three pages: Home, Coffee, and Books. The Coffee page has a list of coffees and links to
see the description of a coffee. Similarly, the Books page has a list of books, with links to see
a summary of a book. The summary includes another link to see the details of a book, which is a
separate page but still under the Books tab.

We want to achieve several goals in this example:

- Highlight the active tab
- Be able to display more than one page under the same tab
- Go to a page with a button
- Go to a page with a link and route
- Call the same code whether going to a page with a button or a link
- Reflect the current route in the browser's location bar even when going to a page with a button
- Reflect the route from a model snapshot
- Go directly to a page if the initial URL includes a route.

## Meiosis Setup

We'll start with our usual Meiosis Setup:

```javascript
import flyd from "flyd";
import ReactDOM from "react-dom";

import { app } from "./app";

// Meiosis Setup
const initialModel = app.model();
const update = flyd.stream();
const applyUpdate = (model, modelUpdate) => modelUpdate(model);
const models = flyd.scan(applyUpdate, initialModel, update);

// Rendering
const element = document.getElementById("app");
const view = app.create(update);
models.map(model => ReactDOM.render(view(model), element));
```

This should look familiar by now. If not, please review
[The Fundamental Meiosis Setup](The-Fundamental-Setup).

## The Model

From the code above, you'll notice that the entry point to our application code is `app`. We
obtain the initial model from `app.model()`:

```javascript
export const app = {
  model: () => ({
    page: home.page,
    params: {},
    coffees: [
      { id: "c1", description: "Coffee 1" },
      { id: "c2", description: "Coffee 2" }
    ],
    books: [
      { id: "b1", title: "Book 1" },
      { id: "b2", title: "Book 2" }
    ]
  }),
  //...
};
```

The `page` property represents the current page. We initialize the model with `home.page`, which
we'll look at in a moment. We also have `params` to represent any parameters needed for the page.
Finally, we have data for coffees and books. These would normally come from a data source. They
are hardcoded here for simplicity's sake, so that we can focus on the topic of page navigation
and routing.

## The Home Page component

Here is the Home page component:

```javascript
import React from "react";

import { assoc } from "./util";

export const home = {
  page: {
    id: "Home",
    tab: "Home"
  },
  create: _update => _model => (<div>Home Page</div>),
  display: update => update(assoc("page", home.page))
};
```

The `page` property, which we referred to in the initial model, contains the page's unique id
and the tab to which the page belongs. Having a `tab` property that is separate from the `id`
allows us to have more than one page belonging to the same tab. Each page will have its own
`id` while having the same `tab` value.

The `create` function gets the `update` and returns a function of the model that returns the
view. This is the same component-creating pattern that we looked at in the
[Assembling Components](Assembling-Components) section. In this simple component, `update`
and `model` are not used, and as such are prefixed with underscores.

Finally, the `display` property makes available a function to display the Home page. It uses
the `update` callback to set the `page` property on the model to the home page. The `assoc`
is a simple utility function, defined along with `merge` in `util.js`:

```javascript
export const assoc = (prop, value) => model => {
  model[prop] = value;
  return model;
};

export const merge = source => target => Object.assign(target, source);
```

## The Coffee Page component

Here is the Coffee page component:

```javascript
import React from "react";

import { merge } from "./util";

export const coffee = {
  page: {
    id: "Coffee",
    tab: "Coffee"
  },
  create: update => {
    const actions = {
      coffeeDescription: id => () => coffee.display(update, { id })
    };

    return model => (<div>
      <p>Coffee Page</p>
      <ul>
        {model.coffees.map(coffee =>
          <li key={coffee.id}>
            <a href="#" onClick={actions.coffeeDescription(coffee.id)}>{coffee.description}</a>
            {" "}
            <button className="btn btn-default btn-xs"
                onClick={actions.coffeeDescription(coffee.id)}>
              {coffee.description}
            </button>
          </li>
        )}
      </ul>
      {model.params.id ? <div>Description of coffee {model.params.id}</div> : null}
    </div>);
  },
  display: (update, params) => update(merge({ page: coffee.page, params }))
};
```

We have the same component structure, with the component's `page`, `create, and `display`. This
component displays a Coffee page with a list of coffees, each with a link and a button to
display a more detailed description of that coffee.

At this point, both the link and the button call `actions.coffeeDescription` to display the
page with the selected coffee id. In the next section, we'll change the link to use a route.

Here we also see how the `params` property in the model is used. If there is an id present, the
page knows to display the details of that coffee id.

Having the Coffee page function both with and without a coffee id will serve as a good example
when we look at routing.

## The Book Page component

The book page is similar to the coffee page:

```javascript
import React from "react";

import { bookSummary } from "./bookSummary";
import { merge } from "./util";

export const books = {
  page: {
    id: "Books",
    tab: "Books"
  },
  create: update => {
    const actions = {
      bookSummary: id => () => bookSummary.display(update, { id }),
    };

    return model => (<div>
      <p>Book Page</p>
      <ul>
        {model.books.map(book =>
          <li key={book.id}>
            <a href="#" onClick={actions.bookSummary(book.id)}>{book.title}</a>
            {" "}
            <button className="btn btn-default btn-xs"
                onClick={actions.bookSummary(book.id)}>
              {book.title}
            </button>
          </li>
        )}
      </ul>
    </div>);
  },
  display: (update, params) => update(merge({ page: books.page, params }))
};
```

One difference with the Coffee page is that clicking on a book displays its summary using a
separate Book Summary page. That Summary page in turn has a link to display the details of a
book on another separate page, while all pages remain in the Books tab.

Here is the Book Summary page:

```javascript
import React from "react";

import { books } from "./books";
import { bookDetails } from "./bookDetails";
import { merge } from "./util";

export const bookSummary = {
  page: {
    id: "BookSummary",
    tab: "Books"
  },
  create: update => {
    const components = {
      books: books.create(update)
    };
    const actions = {
      bookDetails: id => () => bookDetails.display(update, { id })
    };

    return model => (<div>
      {components.books(model)}
      <p>Summary of book {model.params.id}</p>
      <a href="#" onClick={actions.bookDetails(model.params.id)}>View details</a>
      {" "}
      <button className="btn btn-default btn-xs"
          onClick={actions.bookDetails(model.params.id)}>
        View details
      </button>
    </div>);
  },
  display: (update, params) => update(merge({ page: bookSummary.page, params }))
};
```

When displaying the Book Summary, we still want to display the list of books. We easily achieve
this by using the `books` component. As for navigating to the Book Details page, this is done
in the same fashion as we have done so far, by calling the page's `display` function.

Finally, the Book Details page:

```javascript
import React from "react";

import { merge } from "./util";

export const bookDetails = {
  page: {
    id: "BookDetails",
    tab: "Books"
  },
  create: _update => model => model.params.id ?
    (<p>Details of book {model.params.id}</p>) : null,
  display: (update, params) => update(merge({ page: bookDetails.page, params }))
};
```

The purpose of these scenarios is to look at how we can handle them with routing. In the meantime,
though, the code as we have it here shows how we can have page navigation without _needing_ to
use routes. All three book pages use the `"Books"` tab to be displayed in the same tab, while each
having their own unique id.

## Page Navigation

Let's now look at how we put all these components together in the `app`:

```javascript
import React from "react";

import { home } from "./home";
import { coffee } from "./coffee";
import { books } from "./books";
import { bookSummary } from "./bookSummary";
import { bookDetails } from "./bookDetails";

export const app = {
  model: () => ({
    // same as before
  }),

  create: update => {
    const pageMap = [home, coffee, books, bookSummary, bookDetails].reduce(
      (acc, next) => {
        acc[next.page.id] = next.create(update);
        return acc;
      }, {}
    );

    return model => {
      const currentPageId = pageMap[model.page.id] ? model.page.id : home.page.id;
      const currentTab = model.page.tab;
      const page = pageMap[currentPageId];
      const isActive = tab => tab === currentTab ? "active" : "";

      return (
        <div>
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
              <li className="btn">
                <button className="btn btn-default"
                  onClick={() => home.display(update)}>Home</button>
              </li>
              <li className="btn">
                <button className="btn btn-default"
                  onClick={() => coffee.display(update, {})}>Coffee</button>
              </li>
              <li className="btn">
                <button className="btn btn-default"
                  onClick={() => books.display(update, {})}>Books</button>
              </li>
            </ul>
          </nav>
          {page(model)}
        </div>
      );
    };
  }
};
```

We start by creating a `pageMap` from all components. The `pageMap` object gives us a way to look
up a component from its page id. We build this by using `reduce` to go over each component and
associate its id to the retsult of calling the component's `create` function. That means we can
use the component directly as a view function when we retrieve it from `pageMap`.

Then, in the component's view function, we retrieve the current page id from the model, defaulting
to the home page in case of invalid page id. We can then obtain the component's view function from
`pageMap`. The model also contains the current tab, which we use to create a convenience function
that produces the `"active"` CSS class to highlight the currently active tab.

Finally, we render the view using Bootstrap classes to create a tab view. Each tab has a link to
display the corresponding page. We also have buttons to go to the pages. The links and buttons
call the same function, but again, we'll be converting the links to use routes. Lastly we call
`page(model)` to display the current page.

## Principles / Takeaways

- We can use pages, each with an id and the tab to which they belong, to build navigation.
- Simply by updating the model, we can navigate to another page.
- Although routing can be nice, page navigation does not _require_ routing.

## Up Next

In the [next section](Adding-Routes), we'll add routes to our example.
