# Support

Start with the [live demo](https://stackiid.github.io/transport-logistic/) or the [local setup instructions](./README.md#getting-started). The site demonstrates a fictional freight company. The addresses and telephone numbers shown on the pages are sample data.

## Using the demo

**Where can I track a shipment?**

The shipment card on the home page illustrates a tracking display. The reference number and status are fixed. For a real shipment, use the carrier named on the booking.

**Why did the form clear without an email?**

The forms check input and reset locally. The contact confirmation demonstrates a successful entry. There is no mail delivery, quote queue or subscription service.

**Why does Enterprise stay the same when billing changes?**

Only Starter and Growth have fixed prices. Enterprise displays **Custom** for both billing periods.

## Troubleshooting a local copy

| Symptom                                            | Check                                                                                                                            |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| The server shows a folder listing                  | Start it in the directory containing `index.html`, `pages/` and `assets/`.                                                       |
| The home page works but internal pages lose styles | Preserve the folder structure. From an internal page, `../styles/style.css` and `../scripts/app.js` must resolve successfully.   |
| Icons, layout or animations are missing            | Reload with the browser's Network panel open. Check Tailwind, Font Awesome, GSAP and the shared local files for failed requests. |
| The home page heading is blank                     | Check whether reduced motion is enabled or GSAP failed to load. See [motion checks](./docs/TESTING.md#motion-and-keyboard).      |
| A shared link shows an older image                 | Compare the deployed HTML and image with the [preview checklist](./docs/DEPLOYMENT.md#check-a-shared-link).                      |

## Reporting a problem

Open a report in the [repository issue tracker](https://github.com/stackiid/transport-logistic/issues). Include the page address, browser, screen width, relevant motion preference and steps to reproduce the problem. Describe the expected and actual result.

Use fictional form entries and remove personal details from screenshots. Follow [Security](./SECURITY.md) for reports that need private handling.
