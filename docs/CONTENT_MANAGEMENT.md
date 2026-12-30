# Editing site content

Open the site with the [local server](../README.md#getting-started) before editing. Content lives in the HTML files, so the browser shows saved changes on refresh.

## Shared content

The announcement bar, navigation and footer appear separately in each of the eight pages. To change a phone number, search the project for both the displayed number and `tel:`. Check the [contact page](../pages/contact.html) separately, since its contact block repeats those details.

Use paths relative to the page that contains the link.

| Destination  | From `index.html`     | From a file in `pages/` |
| ------------ | --------------------- | ----------------------- |
| Home         | `index.html`          | `../index.html`         |
| Services     | `pages/services.html` | `services.html`         |
| Browser icon | `assets/favicon.png`  | `../assets/favicon.png` |

Canonical URLs and social images use absolute addresses. See [Deployment](./DEPLOYMENT.md) for the public paths.

## Project cards

In [Projects](../pages/projects.html), each `article` belongs to one filter. The button's `data-filter` and the card's `data-category` must match exactly. The label visitors see can use different wording.

| Button        | Attribute value | Sample cards |
| ------------- | --------------- | -----------: |
| Road Freight  | `road`          |            2 |
| Ocean Freight | `ocean`         |            3 |
| Air Freight   | `air`           |            2 |
| Warehousing   | `warehouse`     |            2 |

To add a warehouse project, duplicate a warehouse article, keep `data-category="warehouse"` and update the heading, visible label, description, photograph and alternative text. Check **Warehousing** and **All Projects**. The `all` value belongs to the reset button alone.

The featured projects on the [home page](../index.html) are separate cards. Edit them directly if the change should appear there too.

## Pricing

In [Pricing](../pages/pricing.html), a fixed price appears in three places within the same span. The initial text and `data-price-monthly` hold the monthly amount. The toggle reads `data-price-yearly` for yearly billing.

```html
$<span data-price-monthly="249" data-price-yearly="2,499">249</span>
<span data-price-period>/month</span>
```

Keep the currency symbol outside the span. The script inserts each amount as written, including thousands separators. Check the price after a full monthly, yearly and monthly cycle. Enterprise uses the text **Custom**.

## FAQ and forms

Keep each FAQ trigger and answer together inside one `.accordion-item`. An initially open item needs both the `open` class and `aria-expanded="true"` on its trigger. Other triggers start with `aria-expanded="false"`.

In a form, `data-required` marks a field for validation. The script searches the field's parent for `.field-error` and the form itself for `data-form-success`. The contact form includes both. The newsletter forms reset without showing a confirmation.

## Page descriptions

When a page's purpose changes, update its title, description, Open Graph fields, X card fields and JSON-LD together. Keep statements about pricing, forms and shipment status accurate for a demonstration. Run the [relevant browser checks](./TESTING.md) after saving.
