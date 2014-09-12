### General tips

#### Styles

You have full access to the `index.html`, so you can add new scripts and/or stylesheets.


#### Scripts
Your scripts should run according to events the application send you. There's one event being sent for each page.


#### States
There's a new `schooljs` version coming that dropped the `school.content` from the UI states. So, for example: it's not `school.content.home` anymore, it's now `school.home`.


#### Creating links on a template
You'll need them for creating links too. Use the `ui-sref` directive in a link element to create a link to a state. E.g.:
```html
<a ui-sref="school.home">Link para a home</a>

<!-- Passando um parâmetro para um link -->
<a ui-sref="school.course({ courseId: course.id })">Link para a página de um curso (vc deve ter esse curso no contexto do seu template)</a>
```