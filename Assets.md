## CSS

You're free to use any css framework or library to create your templates. You have full control of your `index.html` to include anything you want. On the `classic_theme`, for example, we use [Bootstrap](http://getbootstrap.com/) to help us with grids and default styles.

#### SASS

We use Sass pre-compiler instead of plain CSS to write our styles, and by including it to our `classic_theme` we encourage you to do the same. It has a syntax similar to CSS, but some features that make it more mantainable and fast to write code with.

Here are some docs on Sass and Compass:

- http://sass-lang.com/
- http://compass-style.org/

## Javascript

You can also use javascript on your theme, to provide some funcionality you may need. But this code can't run before the page is fully loaded, so we provide a set of Events for each page, to help you run your code at the exact time a resource is ready on your screen.

For example, if you'd like to create a javascript slider on your homepage using a jquery plugin, your slider code have to be written like this:

```js
PubSub.subscribe('school.home', function(){
  // do your magic here
});
```
Your code needs to run into this event, so that everything will be ready when it runs.

## Tools

Here are some great tools we use on our `classic_theme` to manage our assets and workflow:

#### [Bower](http://bower.io/)

We also use bower to manage our front-end dependencies. You can easily manage versioning and keep your team with updated dependencies.

#### [Grunt](http://gruntjs.com/)

We use grunt for building and deploying our `classic_theme`, we have plugins that helps you create a local development server that use your real data and to help you deploy your theme with only one command.
