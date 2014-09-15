Directives are custom HTML elements or attributes that adds funcionality to your page. You can use the following directives:

### `link-to`
Creates a link to another page of the school.

- Type: Attribute

#### Arguments
- state
The page state which you want to create a link to.

Example:
```html
<!-- Creates a link to the school home -->
<a link-to="school.home"></a>
```

### `add-to-cart`
Provides to an element the funcionality of adding a product to cart.

#### Arguments
- product
Product to be added to cart.

Example:
```html
<!-- If you're on a schoolProducts list -->
<div ng-repeat="schoolProduct in schoolProducts">
  <button type="button" add-to-cart="schoolProduct">Add this product to cart</button>
</div>

<!-- Or if you're on a detail page, where your context variable name is "schoolProduct" -->
<a add-to-cart="schoolProduct">Add this item to cart</a>
```

### `content-tree`
Shows the course's content tree. You can customize the tree node's templates by editing the `contentNode.html` template. There are two `contentNode.html` templates, that are decided by the `type` attribute. They are:

- `contentNode.html`
It edits the tree that is displayed on course sales page.

- `student/dashboard/contentNode.html`
It edits the node that is displayed on the student's dashboard. This node must have a link to the class/activity media.

#### Attributes

- type
It can be two types: `home` or `dashboard`, depending on where you want to display the tree.

- ng-model
The course that will have the content displayed. 

Example:
```html
<content-tree type="home" ng-model="course"></content-tree>
```

### `ui-view`
Container that will receive child views.

- Type: Element or attribute

Example: on `layout.html` there must be the site's header, footer and a: 
```html
`<div ui-view></div>`
```
that will receive the app content. 

### Angular built-in directives

For documentation on angular directives, please refer to [their docs](https://docs.angularjs.org/api/ng/directive)