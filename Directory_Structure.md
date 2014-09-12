## Directory structure

After cloning the repo, you will have the following files and folders inside your theme app:

```
├── assets
    ├── fonts
    ├── images
    ├── scripts
    ├── styles
├── schemas
    ├── course.json
    ├── courses.json
    ├── home.json
    ├── page.json
    └── student
        ├── dashboard
        |   ├── contact.json
        |   ├── content.json
        |   ├── course.json
        |   ├── enrollments.json
├──templates
    ├── checkout
    │   ├── cart.html
    │   ├── complete.html
    │   ├── connect.html
    │   ├── payment.html
    │   └── success.html
    ├── contentNode.html
    ├── course.html
    ├── courses.html
    ├── home.html
    ├── layout.html
    ├── page.html
    └── student
        ├── dashboard
        │   ├── contact.html
        │   ├── content.html
        │   ├── contentNode.html
        │   ├── course.html
        │   └── enrollments.html
        ├── login.html
        └── register.html
├── index.html
├── favicon.ico
```

### `layout.html`
Base template, containing base header and footer.

#### Variables

- $session (the current session information)

### `home.html`
School's home content

#### Variables

- School Products
- Categories

### `courses.html`
School courses listing

#### Variables

- School Products
- Categories

#### Functions

- hasCategory - Verifies if the school product has a category

### `course.html`
Course detail page

#### Variables

- School Product
- School Product Topics
- Course Modules & Contents

#### Functions

- hasCategory - Verifies if the school product has a category

### `page.html`
Static page template

#### Variables

- Title
- Content

### `student/login.html`
Student's login page

### `student/register.html`
Student's register page

### `student/dashboard/enrollments.html`
Student's dashboard main page. Shows the courses he's enrolled

#### Variables

- Enrollments

### `student/dashboard/course.html`
Course consumption first page, with forum question, reviews and progress

#### Variables

- School Product
- Course Modules & Contents
- Reviews
- Forum Questions
- Lesson Progress

### `student/dashboard/content.html`
Course consumption page

#### Variables

- Media
- Lesson
- School Product
- Course Modules & Contents
- Forum Questions


### `student/dashboard/contact.html`
Student's dashboard page to contact the school

#### Variables

- Messages