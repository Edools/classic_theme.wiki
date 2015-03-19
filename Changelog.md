## 0.8.0

Complete diff: https://github.com/Edools/classic_theme/pull/41/files

### Styles
- Changed SASS compilation tool from `grunt-libsass` to `grunt-sass` on `Gruntfile.js`
- Added a `_custom_bootstrap.scss` file in `assets/styles` and imported it in `main.scss` so we could easily customize bootstrap styles
- Added several mixins to `base/_mixins.scss`
- Added some color variables on `base/_variables.scss`
- Added several custom button styles to `components/_buttons.scss`
- Changed the default body background color on `core/_basic.scss`
- Added a `.light-gray-text` util class on `core/_typography.scss`
- Added a `.center` util class on `core/_util.scss`
- Added an id selector `#box-viewer` to `layout/dashboard/_content.scss` to control the size of the Box document viewer
- Changed and added several files on `layout/forums` for the new forum experience
- Added the folder `layout/messages` to hold the Messages feature styles

### Templates
- Removed the `schoolProducts` variable from all the `templates/checkout` templates and added the `order` variable with the same purpose, but more conceptually right. The variable follows this model:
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
- Added forum templates on folder `templates/forum`, for the new forum experience
- Changed the forum main page state name to `school.forums.list`
- Fixed the verification if course has content on product landing page (`templates/product.html`)
- Fixed the duplication of the `media-player` on `templates/student/dashboard/content.html`
- Fixing the link to the class on `templates/student/dashboard/contentNode.html` to use `class.id` instead of `class.lesson.id`
- Added the Message feature templates on `templates/student/messages` folder