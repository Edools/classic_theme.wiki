## Schemas
Allow the user to define a `schema`, for transforming the data on pages. Creating new properties for context variables or event new context variables, to be used on the templates.

Examples:

- Changing the properties of a certain context variable:
```json
{
  "models": {
    "school_product": {
      "promo": "hasCategory('Promoção')(obj)"
    }
  }
}
```
- Creating new variables to use on a page, based on the ones that already exists:
```json
{
  "topo": "_.sample(_.filter(school_products, hasCategory('Topo')))",
  "destaque": "_.filter(school_products, hasCategory('Destaque'))",
  "cursos": "school_products"
}
```