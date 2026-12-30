# Security

## Reporting a vulnerability

Use the [repository security page](https://github.com/stackiid/transport-logistic/security) and select **Report a vulnerability** if the option is available. Otherwise, [contact the maintainer](https://github.com/stackiid) through a private contact method listed on the profile. If neither option is available, request a private reporting channel in a public issue and withhold the details.

Include the affected URL or file, the browser you used, the steps that produced the issue and the impact you observed. Use a local copy and fictional records for reproduction. Remove credentials, private addresses and shipment details from attachments.

## Data handled by the demo

The contact form accepts a name, email address, service selection and shipment details. The newsletter forms accept an email address. In [the site script](./scripts/app.js), the submit handler cancels the default submission and clears valid entries. The site has no account system, shipment database or form delivery endpoint.

The browser requests scripts, fonts, icons and photographs from external hosts. Review the resource URLs in the HTML when investigating unexpected network activity. Keep secrets out of the HTML, scripts, images and repository history.

## Reporting other issues

Placeholder links, sample data and form behavior are covered in [Support](./SUPPORT.md). Use the public issue tracker for ordinary display or navigation problems.
