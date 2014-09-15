On Edools 2 you can create your own custom pages, to fully customize your site. You can create them on the admin and then use them on your theme. 

To create a link for your custom page, you have to know that page's slug. For example, if your page slug is `/about`, you can create your link like this:
```html
<a link-to="school.page.about">About the school</a>
```

What if your slug has more than one word? For example, your page slug is `/extra-activities`. In these cases, the state to use on the link will always be camel case:
```html
<a link-to="school.page.extraActivities">Link to extra activities</a>
```

