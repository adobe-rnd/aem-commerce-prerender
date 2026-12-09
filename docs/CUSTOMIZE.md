# Rendering Logic & Customizations

## JSON-LD: use plain text, not HTML

This guidance applies to both the [PDP JSON-LD generator](/actions/pdp-renderer/ldJson.js) and the [PLP JSON-LD generator](/actions/plp-renderer/ldJson.js), including any custom schemas you add.

Use plain text in JSON-LD text properties, including product `description` values and custom `FAQPage` answer `text`. Keep paragraphs, lists, emphasis, and links in the visible HTML body, not in JSON-LD strings. This is guidance for publishing through Bring Your Own Markup (BYOM) on Edge Delivery Services, not a restriction in JSON-LD syntax.

### Why HTML doesn't belong in these values

JSON-LD is embedded in a `<script type="application/ld+json">` element. The browser doesn't execute that data as JavaScript, but the HTML parser still recognizes a literal `</script>` sequence as the end of the element. Untrusted content could close the element and inject markup, creating a cross-site scripting (XSS) risk. See the [HTML standard's script-content restrictions](https://html.spec.whatwg.org/multipage/scripting.html#restrictions-for-contents-of-script-elements).

Edge Delivery Services processes incoming BYOM HTML rather than serving it unchanged. HTML in JSON-LD values can be encoded during preview or publication even if the generated file in App Builder storage contains literal tags. Treat this protective encoding as expected behavior. Change the generated data rather than bypassing publication protections or decoding the published values to restore HTML. For details, see [Keep HTML out of JSON-LD](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/aem-prerender/#keep-html-out-of-json-ld) in the Commerce Storefront documentation.

### Customization checklist

- Convert rich-text source fields to readable plain text before assigning them to JSON-LD. Preserve word boundaries and the meaning of list items; don't copy HTML or HTML-encoded tags into the value.
- Render the formatted version, including product and policy links, in the visible page body using the PDP or PLP templates. Keep the structured data consistent with that visible content.
- Escape the serialized JSON before it reaches `{{{ ldJson }}}` in `head.hbs`, for example `JSON.stringify(data).replace(/</g, '\\u003c')`. The default renderers don't do this, and only `description` is tag-stripped; `name`, `sku`, variant attributes, bundle option titles, `brand`, and breadcrumb names are inserted as-is. Plain-text conversion doesn't replace output escaping.
- Check the JSON-LD and visible body in both the preview and published page source, not only in App Builder storage.

### Custom FAQ schemas

Google stopped displaying FAQ rich results on May 7, 2026; see the [FAQ rich-result deprecation notice](https://developers.google.com/search/updates#faq-deprecation). Keep useful FAQ content and its formatting in the visible page body. If you retain `FAQPage` structured data for another consumer, use plain-text answers; otherwise, consider removing that schema without removing the visible FAQ. This retirement doesn't apply to other structured data, such as `Product` or `BreadcrumbList`.

## PDP (Product Detail Pages)

### Structured data

#### GTIN & Product Codes

GTIN [is strongly recommended](https://support.google.com/merchants/answer/6324461) in the structured data but not mandatory.

From [ldJson.js](/actions/pdp-renderer/ldJson.js#L73)

```js
/**
 * Extracts the GTIN (Global Trade Item Number) from a product's attributes.
 * Checks for GTIN, UPC, or EAN attributes as defined in the Catalog.
 *
 * @param {Object} product - The product object containing attributes
 * @returns {string} The GTIN value if found, empty string otherwise
 */
function getGTIN(product) {
  return (
    product?.attributes?.find((attr) => attr.name === 'gtin')?.value ||
    product?.attributes?.find((attr) => attr.name === 'upc')?.value ||
    product?.attributes?.find((attr) => attr.name === 'ean')?.value ||
    product?.attributes?.find((attr) => attr.name === 'isbn')?.value ||
    ''
  );
}
```

You can customize this function to use your own logic logic to retrieve the GTIN code, even from external sources, during the rendering process.

### Templates

The main customization point to define markup structure is [the templates folder](/actions/pdp-renderer/templates)
Those files follow the [Handlebars](https://handlebarsjs.com/) syntax and the referenced variables can be defined in [render.js](/actions/pdp-renderer/render.js)

## PLP (Product Listing Pages)

### Structured data

The PLP renderer generates [CollectionPage](https://schema.org/CollectionPage) JSON-LD with an `ItemList` of products and a `BreadcrumbList`. The logic is defined in [ldJson.js](/actions/plp-renderer/ldJson.js).

### Category Image Selection

The PLP renderer selects a category image for the `og:image` meta tag and general display. By default it prefers an image with the `BASE` role, falling back to the first available image.

From [render.js](/actions/plp-renderer/render.js):

```js
const categoryImage = categoryData.images?.find((img) => img.roles?.includes('BASE')) || categoryData.images?.[0];
```

You can customize this to match a different role (`SMALL`, `THUMBNAIL`, `SWATCH`) or a custom role defined in your catalog.

### Templates

PLP markup templates follow the same [Handlebars](https://handlebarsjs.com/) pattern as PDP. The templates are in [the templates folder](/actions/plp-renderer/templates) and the referenced variables can be defined in [render.js](/actions/plp-renderer/render.js).

## E2E Testing

End-to-end tests verify that the deployed `pdp-renderer` and `plp-renderer` actions return correctly structured HTML and JSON-LD. They run against your live Adobe I/O Runtime deployment.

### Configuration

Test inputs are defined in [`e2e/config.json`](/e2e/config.json):

```json
{
  "pdpSku": "ADB177",
  "plpSlug": "apparel"
}
```

- `pdpSku` -- the product SKU to use for PDP rendering tests
- `plpSlug` -- the category slug to use for PLP rendering tests

Update these values to match products and categories available in your catalog.

### Running the tests

```bash
npm run e2e
```

The tests validate structural correctness and field-level checks on the rendered HTML and JSON-LD, without asserting on catalog-specific values like product names or image domains.
