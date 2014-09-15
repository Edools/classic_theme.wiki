Templates are your HTML files, it's the thing that give you the freedom to have any structure you want on your site. This templates follow a [directory structure] and there's one for each page. 

### Variables

Each template have some context variables and functions, that will add content to your site. For example, on the course's detail page, we have the `schoolProduct` variable. To use this course's title on the `course.html` template you could use:

```html
<h2>{{ schoolProduct.title }}</h2>
```

So, when the page is loaded, the `schoolProduct.title` value will be rendered on that `h2` element.

### Rendering lists

Another good example, is when you have a list to show. For example, on home template we have the `schoolProducts` list. To iterate over it, you could write:

```html
<div ng-repeat="schoolProduct in schoolProducts">
  <h2>{{ schoolProduct.title }}</h2>
</div>
```
That way, it'll iterate over the list and render every `schoolProduct` in there.

### Using directives

A key principle you need to understand when creating a theme are directives. Directives are custom HTML elements or attributes that you can use in your templates to add funcionality to it. 

For example, if you want to create a link to the homepage of your school, use the `link-to` directive on a `<a></a>` element:

```html
<a link-to="school.home">Link to home</a>
```

And let's say you also want to create a link to the course's detail page, and the template you're editing has the `schoolProduct` variable on its context. You can do it like this:

```html
<a link-to="school.course({ courseId: schoolProduct.id })">Link to a course page</a>
```

This way, it'll know what course page to go. This `link-to` directive is one of many you can use on your templates. Click [here](Directives) to check to full list.

### States

When we created those links, we used the `school.home` and `school.course` values to indicate what pages we'd like to link. These are the states and they are the reference of pages for creating links. 

There are some states that can be accessed only by logged in users, like the `school.dashboard.enrollments`, that is the main page of student's dashboard and show all the courses that he's enrolled. 

Click [here](States) to check the full list of states.