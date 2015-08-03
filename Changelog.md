## 0.8.2-beta.27
* changing some style on `app/assets/styles/layout/forums/_question.scss`.
* Adding some new html to make forum questions editable and erasable at `app/templates/forums/question.html`, with functions to apply with ng-click like `eraseAnswer(answer)`, `editAnswer(answer)` and `updateAnswer(answer)`.

## 0.8.2-beta.26
* Adding google analytics remarketing new attributes to `ga-ecommerce-track`. Now there is an attribute `remarketing` that can be false or true, and an attribute `conversionId` that can receive the google analytics conversion ID.

## 0.8.1
* Now when sanitizing a HTML value, using `ed-bind-html` instead of `ng-bind-html`. It fixes a security bug with embeds

## 0.8.0
* Added the `Appfile.json` file, which describes what apps and versions you’re going to use on your theme
* Removed the `edools-server` task from `Gruntfile.js` and added `connect` task with `edools-connect-middleware` instead, which requires your `theme_id` and `deploy_token`
* Now using `grunt-sass` instead of `grunt-libsass` for SASS compilation
* Removed domain name from `edools_deploy` task on `Gruntfile.js` and adding the `Appfile.json` content
* Separating the `grunt-cdnify` tasks for `html` and `css`, since their urls should be built diferently
* Removed `bower.json` dependency on `bootstrap-sass` and added `bootstrap-sass-official` 
* Removed `params.json` file, since your params now come directly from production
* Changed `edools-theme` version on index.html from `0.2.6` to `0.3.0`
* Changed `ui-view="content"` to `ui-view="root"` at `layout.html`

## 0.8.0-beta.33
* Added support for Wistia videos

## 0.8.0-beta.31
* Fixed content consumption stability bugs
* Added `bulletins.html` template to show the student bulletin board of a specific course or path
* On `content.html` and `extraContent.html` replaced the `<activity>` and `<media>` tags for a `<div ui-view></div>`, for when the student clicks on a lesson or an extraContent the state won't be refreshed and the content will load without reloading the whole content tree. On top of that, we added `media.html` template to hold the replaced tags and be loaded into the `ui-view` mentioned above.

## 0.8.0-beta.18
* Added forum category filter by url. Now you can link to `school.forums.list` passing the `category` parameter. Example:

  ```html
  <!-- The url of this link will be: /forums?category=category1 -->
  <a link-to="school.forums.list({ category: 'category1' })">Category 1</a>
  ```

## 0.8.0-beta.17
* Fixed a price internationalization problem, where prices were shown like this `R$1,500.00` and should be shown like this `R$1.500,00`

## 0.8.0-beta.16
* Added `if-user` and `has-role` directives to control user flow. Examples:

  ```html
  <!-- Possible values: "student" and "collaborator" -->
  <div if-user="collaborator">
    This is showed only if the user is a collaborator
  </div>

  <!-- can receive any valid role title as argument -->
  <div has-role="Administrador Geral">
    This is showed only if the user has a role with title "Administrador Geral"
  </div>
  ```

## 0.8.0-beta.15
* Fixed a bug on content tree where course modules would repeat themselves on tree root

## 0.8.0-beta.14
* Added `filterByForumCategory` filter available on `forums.html`. It works as the following example:
  ```html
  <!-- Fixed filter -->
  <div ng-repeat="forum in forums | filterByForumCategory:'myCategory'">
  // your markup
  </div>

  <!-- or with a function to trigger it -->
  <button type="button" ng-click="selectCategory('myCategory')"></button>
  <button type="button" ng-click="selectCategory('myCategory2')"></button>

  <div ng-repeat="forum in forums | filterByForumCategory:selectedCategory">
  // your markup
  </div>
  ```

## 0.8.0-beta.13
* Added `back-button` directive, to go back to any previous history page
* Added a back button to `bulletin.html` page

## 0.8.0-beta.12
* Pagination is hidden if there's only one page

## 0.8.0-beta.11

### Styles
* Added the file `layout/dashboard/bulletin` to hold the Bulletinboard feature styles

### Templates
* Removed every reference to `$loader.isLoading`. Now the way to hide some element while the data loads is the attribute `hide-on-load`, passing the loader name of the current page.
* Changed the dashboard course consumption pages to be more customizable, with an HTML file for each state. Meaning that "course.html", "content.html" and the new "extraContents.html" now render a whole new page each one, so that they can be better modifiable than it was before.
* Due to the previous change, some states have changed either:
  - `school.dashboard.enrollments.course` is now `school.dashboard.course.detail`
  - `school.dashboard.enrollments.course.content` is now `school.dashboard.course.content`
  - `school.dashboard.enrollments.course.extraContent` is now `school.dashboard.course.extraContent`
  - `school.dashboard.enrollments.path` is now `school.dashboard.path`
* As mentioned above, added the `templates/student/dashboard/extraContent.html` to render the extra content consumption page
* Added a Bulletin board panel to both `dashboard/course.html` and `dashboard/path.html` to show the list of school bulletins to Paths, Courses or Course classes
* Added the `templates/student/dashboard/bulletin.html` file to show the school bulletin detail. It can be linked from both `path.html` and `course.html` pages and it's state is `school.dashboard.bulletin`. It accepts the following parameters: `enrollmentId`, `courseId`, `courseClassId`, `pathId`
* Fixed a pagination bug where multiple paginations on same page didn't work by bringing `ed-pagination` attribute to the parent of its `<ul>` container. For example:
  ```html
  <!-- BEFORE -->
  <div class="center">
    <ul class="pagination" ed-pagination="..." refresh="...">
      ...
    </ul>
  </div>

  <!-- AFTER -->
  <div class="center" ed-pagination="..." refresh="...">
    <ul class="pagination">
      ...
    </ul>
  </div>
  ```

## 0.8.0-beta.10

### Styles
* Changed SASS compilation tool from `grunt-libsass` to `grunt-sass` on `Gruntfile.js`
* Added a `_custom_bootstrap.scss` file in `assets/styles` and imported it in `main.scss` so we could easily customize bootstrap styles
* Added several mixins to `base/_mixins.scss`
* Added some color variables on `base/_variables.scss`
* Added several custom button styles to `components/_buttons.scss`
* Changed the default body background color on `core/_basic.scss`
* Added a `.light-gray-text` util class on `core/_typography.scss`
* Added a `.center` util class on `core/_util.scss`
* Added an id selector `#box-viewer` to `layout/dashboard/_content.scss` to control the size of the Box document viewer
* Changed and added several files on `layout/forums` for the new forum experience
* Added the folder `layout/messages` to hold the Messages feature styles

### Templates
* Removed the `schoolProducts` variable from all the `templates/checkout` templates and added the `order` variable with the same purpose, but more conceptually right. The variable follows this model:
  ```js
  order = {
    items: [{
      id: 1,
      total: 1000, // in cents
      amount_to_pay: 1000, // (price after coupon applied) in cents
      schoolProduct: {
        title: 'My product',
        description: 'My description',
        logo: 'https://path.to.my.logo'
      }
    }]
  }
  ```
* Added forum templates on folder `templates/forum`, for the new forum experience
* Changed the forum main page state name to `school.forums.list`
* Fixed the verification if course has content on product landing page (`templates/product.html`)
* Fixed the duplication of the `media-player` on `templates/student/dashboard/content.html`
* Fixing the link to the class on `templates/student/dashboard/contentNode.html` to use `class.id` instead of `class.lesson.id`
* Added the Message feature templates on `templates/student/messages` folder