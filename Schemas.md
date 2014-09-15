Schemas allow you to interact with the data on a page. Using them you can extend the context variables on a page, creating new properties for them, or event creating new  variables. All of it by using the values you already have.

Each template can have a schema, they follow the same directory structure. Let's say you want to create a schema for your homepage. Your template will be `templates/home.html` and your schema `schemas/home.json`.

On this schema you want to define whether a course has a discount or not. You can write your schema like this:

```json
{
  "models": {
    "schoolProduct": {
      "hasDiscount": "hasCategory('Discount')(obj)"
    }
  }
}
```
This will create a `hasDiscount` variable that is a boolean (true|false) on all courses that have a `Discount` category. After writing your schema, your could use like this on your template:

```html
<h2>{{ schoolProduct.title }}</h2>
<span ng-if="schoolProduct.hasDiscount">This course has a huge discount :)<span>
```

Another feature of schemas is creating new variables on your context. For example, on your homepage you'd like to have 3 sessions. 

- The first one is a slider, where you want to put the courses marked with a category named `Top`. 
- The second section will show only the courses that are marked with the `Highlight` category. 
- And the third will show all the courses.

This schema, will look something like this:

```json
{
  "top": "_.filter(schoolProducts, hasCategory('Top'))",
  "highlights": "_.filter(schoolProducts, hasCategory('Highlight'))",
  "courses": "schoolProducts"
}
```

And you can use these new variables like this on your `home.html` template:

```html
<section id="#slider">
  <ul>
    <!-- render each item on your `top` list -->
    <li ng-repeat="course in top"> {{ course.title }} </li>
  </ul>
</section>

<section id="#highlights">
  <!-- render each item on your `highlights` list -->
  <article ng-repeat="course in highlights">
    <h4>{{ course.title }}</h4>
  </article>
</section>

<section id="#all">
  <!-- render each item on your `courses` list -->
  <article ng-repeat="course in courses">
    <h4>{{ course.title }}</h4>
  </article>
</section>
```

This schema uses the [lodash](http://lodash.com/docs) library to create one line filters like these.