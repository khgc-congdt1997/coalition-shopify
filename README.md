# Collection template: with-variants

Shopify Dawn 15.3.0 with a collection template that displays each color of a
product as a separate card (for example, “WOMENS LONG CARDIGAN - Green”). Each
card uses that color's variant image and price and links to the product with the
variant selected.

## Custom files

- `templates/collection.with-variants.liquid`
- `sections/main-collection-with-variants.liquid`
- `snippets/card-product-variant.liquid`

The stock Dawn theme files are unchanged.

## Setup

1. Upload this theme to your Shopify store.
2. In the theme editor, open the collection template settings and set **Color
   option names** to match your product option (defaults to `Color,Colour`).
3. Assign the `with-variants` template to a collection.

Product data is not included. Products need a color option and, for best
results, an image assigned to each color variant.

## License

This theme is based on Shopify Dawn. See [LICENSE.md](LICENSE.md) for the
applicable license.
