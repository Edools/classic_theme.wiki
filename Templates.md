### Directory structure
```
├──templates
    ├── checkout
    │   ├── cart.html
    │   ├── complete.html
    │   ├── connect.html
    │   ├── payment.html
    │   └── success.html
    └── student
    │   ├── dashboard
    │   │   ├── content.html
    │   │   ├── contentNode.html
    │   │   ├── course.html
    │   │   └── enrollments.html
    │   ├── login.html
    │   └── register.html
    ├── contentNode.html
    ├── course.html
    ├── courses.html
    ├── home.html
    ├── layout.html
    └── page.html
```

### `layout.html`
Base template, containing base header and footer. It must contain this tag to display the site's content:
```html
<div ui-view="content"></div>
```

#### Variables

- $session.get() - The current user session. Returns `undefined` if user is not logged in.

```js
{
  first_name: 'Bruce',
  last_name: 'Wayne',
  email: 'imbatman@wayneentreprises.com'
}
```

### `home.html`
School's home content

#### Variables

- `schoolProducts` - All the published courses.
```js
schoolProducts: [{
  id: 1,
  title: 'Course 1',
  subtitle: 'Course 1 subtitle',
  description: '<p>HTML description</p>',
  logo: 'https://url-to-the-logo.png',
  published: true,
  categories: [{
    title: 'Category 1'
  }],
  product: {
    price: 1000 // price in cents
  }
}]
```

- `categories` - All the categories that aren't content flags
```js
categories: [{
  id: 1,
  title: 'Category 1'
}, {
  id: 2,
  title: 'Category 2'
}]
```

### `courses.html`
School courses listing

#### Variables

- `schoolProducts` - All the published courses.
```js
schoolProducts: [{
  id: 1,
  title: 'Course 1',
  subtitle: 'Course 1 subtitle',
  description: '<p>HTML description</p>',
  logo: 'https://url-to-the-logo.png',
  published: true,
  categories: [{
    title: 'Category 1'
  }],
  product: {
    price: 1000 // price in cents
  }
}]
```

- `categories` - All the categories that aren't content flags
```js
categories: [{
  id: 1,
  title: 'Category 1'
}, {
  id: 2,
  title: 'Category 2'
}]
```

### `course.html`
Course detail page

#### Variables

- `schoolProduct` - The selected course
```js
schoolProduct: {
  id: 1,
  title: 'Course 1',
  subtitle: 'Course 1 subtitle',
  description: '<p>HTML description</p>',
  logo: 'https://url-to-the-logo.png',
  published: true,
  categories: [{
    title: 'Category 1'
  }],
  topics: [{
    id: 1,
    title: 'Topic 1',
    description: 'Topic 1 description'
  }],
  modules: [{
    id: 1,
    title: 'Course module 1',
    classes: [{
       id: 1,
       lesson: {
         title: 'Lesson 1',
         media: {
           type: 'Video'
         }
       }
    }]
  }],
  product: {
    price: 1000 // price in cents
  }
}
```

### `page.html`
Static page template

#### Variables

- `page` - The selected page
```js
page: {
  id: 1,
  title: 'Page 1',
  name: 'page1',
  slug: 'page-1',
  content: '<p>Page HTML content</p>'
}
```

### `student/login.html`
Student's login page

### `student/register.html`
Student's register page

### `student/dashboard/enrollments.html`
Student's dashboard main page. Shows the courses he's enrolled

#### Variables

- `enrollments` - The student enrollments
```js
enrollments: [{
  id: 1,
  course: {
    id: 1,
    title: 'Course 1',
    subtitle: 'Course 1 subtitle',
    description: '<p>HTML description</p>',
    logo: 'https://url-to-the-logo.png',
    published: true,
    categories: [{
      title: 'Category 1'
    }]
  }
}]
```

### `student/dashboard/course.html`
Course consumption first page, with forum question, reviews and progress

#### Variables

- `schoolProduct` - The selected course
```js
schoolProduct: {
  id: 1,
  title: 'Course 1',
  subtitle: 'Course 1 subtitle',
  description: '<p>HTML description</p>',
  logo: 'https://url-to-the-logo.png',
  published: true,
  categories: [{
    title: 'Category 1'
  }],
  topics: [{
    id: 1,
    title: 'Topic 1',
    description: 'Topic 1 description'
  }],
  modules: [{
    id: 1,
    title: 'Course module 1',
    classes: [{
       id: 1,
       lesson: {
         title: 'Lesson 1',
         media: {
           type: 'Video'
         }
       }
    }]
  }]
}
```
- Reviews (not implemented yet)
- Forum Questions (not implemented yet)

### `student/dashboard/content.html`
Course consumption page

#### Variables

- `schoolProduct` - The selected course
```js
schoolProduct: {
  id: 1,
  title: 'Course 1',
  subtitle: 'Course 1 subtitle',
  description: '<p>HTML description</p>',
  logo: 'https://url-to-the-logo.png',
  published: true,
  categories: [{
    title: 'Category 1'
  }],
  topics: [{
    id: 1,
    title: 'Topic 1',
    description: 'Topic 1 description'
  }],
  modules: [{
    id: 1,
    title: 'Course module 1',
    classes: [{
       id: 1,
       lesson: {
         title: 'Lesson 1',
         media: {
           type: 'Video'
         }
       }
    }]
  }]
}
```
- Forum Questions (not implemented yet)