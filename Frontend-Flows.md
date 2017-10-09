# Frontend Flows

The aim of this page is to help developers understand the frontend setup for this project.

Examples are a great way to learn, let's look at the full flow for a `GET` request to the root of the site, i.e. `localhost:3000/`.  The code snippets in this wiki all reference the files at the time this wiki was made, you can browse the files as they were at this time [here (`#d8821e`)](https://github.com/uwblueprint/help-lesotho/tree/d8821e4462805b07b805179a84cfc6dd9761e550)

If we run `rake routes` in our terminal, we should get something showing

```shell
Prefix Verb   URI Pattern                                 Controller#Action
...
...
  root GET    /                                           home#index
```

A peek at the [corresponding controller (`home#index`)](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/controllers/home_controller.rb) shows

```ruby
class HomeController < ApplicationController
  def index
    @posts = Post.order("created_at").last(3).reverse
  end
end
```

So the last 3 posts are made available to the view, [take a look at the partial for that action here](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/views/home/index.slim).  You'll notice at the bottom of the file there is this piece of code:

```slim
section#HomeSearchComponent.homeSearch.card.card-2.mx1.mtn1.mb2.__react-root
```

This HTML5 `<section>` will be rendered with the `id` `HomeSearchComponent` and the class `__react-root` (as well as some other classes).  If we take a look at the [main layout file](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/views/layouts/application.slim) You'll notice the bottom file includes these 4 lines

```slim
- if request.path.start_with?("/admin")
  = javascript_pack_tag "admin"
- else
  = javascript_pack_tag "application"
```

You may be asking yourself, _What's a `javascript_pack_tag`?_.

First of all, a `pack` is just the final output of a webpack bundle, so in this case, there is a `pack` which is essentially a single file holding all the concatenated, minified javascript needed for the page.  The `javascript_pack_tag` is a helper provided by the [`webpacker`](https://github.com/rails/webpacker) gem to insert the `<script>` tag which references that webpack bundle.  The `application` pack refers to all the javascript in the [`app/frontend/application/` directory](https://github.com/uwblueprint/help-lesotho/tree/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend/application) (as well as some other files in the [`app/frontend/common` directory](https://github.com/uwblueprint/help-lesotho/tree/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend/common)

An important file to look at in that directory is [this one (`app/frontend/application/index.js`)](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend/application/index.js), specifically, [this snippet](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend/application/index.js#L13-L39):

```javascript
const APPS = {
  NavBarComponent,
  HomeSearchComponent
};

function renderAppInElement(el) {
  const App = APPS[el.id];
  if (!App) return;

  // Get props from elements data attribute, like the post_id
  let data = el.getAttribute('data');
  data = JSON.parse(data);
  const props = Object.assign({}, data);

  console.log('rendering ' + el.id);

  render(
    <App {...props} />,
    el
  );
}

document.addEventListener('DOMContentLoaded', () => {
  document
    .querySelectorAll('.__react-root')
    .forEach(renderAppInElement);
});
```

So what's going on here?

1. Once the page is loaded, it looks for elements with the `__react-root` class
2. It looks for an object in the `APPS` constant with a key being the same name as the id of the element with the `__react-root` class
3. If such an object exists, it looks to see if any data was sent with it on the element's `data` attribute,
4. It calls preact's `render` method to render that Preact component into that element, passing along whatever data was found in the `data` attribute.

For continuity's sake, let's continue following the `HomeSearchComponent` example.  That `<section>` tag mentioned earlier is now going to have a React element rendered inside of it.  The source code from that React component is [here](`https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend/application/index.js`).  In our case, we didn't pass any data to this component, but if we did, it would appear as an argument to the [constructor for that component](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend/application/home/home-search.jsx#L8)


Now let's look at how we might pass data from the rails backend to the react component.  The `navbar` component is a pretty good example, as it has to know whether the user is logged in or not to determine whether to show the b

Taking a look at the [application layout file](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/views/layouts/application.slim#L18-L23), we can see this snippet:

```slim
= content_tag :div,                   \
  id: "NavBarComponent",              \
  class: "__react-root",              \
  data: {                             \
    logged_in: (current_user != nil)  \
  }.to_json do
```

The `current_user` object is provided by the `devise` gem, and will be `nil` if the user is not signed in.

Again, the [`app/frontend/application/index.js`](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend/application/index.js) takes care of reading the `data` attribute and passing it to the `NavBarComponent` React component, and is read [here](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend/application/home/home-search.jsx)


## ..._Why?_

Here are the benefits that this kind of webpacker/preact configuration allows
- Full control over what is rendered server side or client side 
- By building a single `pack` for the application of the site, the client only needs to load the bundle when browsing the site once.
- Complete removal of [https://robots.thoughtbot.com/a-tour-of-rails-jquery-ujs](https://robots.thoughtbot.com/a-tour-of-rails-jquery-ujs).  (Rails ships with jquery under the hood on its pages for some of its helper tags)
- Webpack
  - The new defacto javascript bundler experience (think gulpjs, grunt, broccoli) but much more powerful, and with a hotloading-capable server to go
  - [Full ES6 support via babel transpilation](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/config/webpack/loaders/babel.js)
  - [Completely segregated code for the application and admin sections of the site, with the `common` modules sharing a single source of truth](https://github.com/uwblueprint/help-lesotho/tree/d8821e4462805b07b805179a84cfc6dd9761e550/app/frontend)
  - [Full preact support in the build pipeline](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/config/webpack/loaders/preact.js)
  - [Environment-specific bundling options (e.g. keeping readable source code in development and using minified code in production](https://github.com/uwblueprint/help-lesotho/blob/d8821e4462805b07b805179a84cfc6dd9761e550/config/webpack/production.js#L16-L27)
  - Complete segregation of frontend javascript from ruby tools and asset pipeline - Webpack treats Javascript as a first-class citizen

# CSS Philosophy
This project uses the [BassCSS framework](http://basscss.com/) for its CSS.  Bass CSS provides small, smart, css utility classes for almost any need.  When styling your views, you should _**always**_ be trying to describe its UI with the Bass CSS classes first.  Most of the time, you will find that you won't even need to create your own CSS class for the element, and you will have described the look of your element with much fewer characters than a CSS Class, _and_ that view file becomes the single source of truth for that element's look and feel! _whoo_
