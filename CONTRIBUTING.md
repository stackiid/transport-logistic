# Contributing to Transport Logistic

Transport Logistic is a static demonstration site. The eight HTML files are the source of the published pages. A change to the text in one header, footer or contact block affects only that file.

## Prepare a change

1. Follow [Getting Started](./README.md#getting-started) to run the site from the repository root.
2. Open the page you plan to edit and one other page that uses the same layout. For navigation work, compare the home page with a page inside `pages/`.
3. Create a branch for one change. Keep unrelated formatting and dependency changes out of the diff.

## Choose the right file

| Change                   | Where to work                                                        | What to check                                                      |
| ------------------------ | -------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Service descriptions     | [Services](./pages/services.html) and the [home page](./index.html)  | The service names also appear in the contact form and footer.      |
| Project cards and prices | [Projects](./pages/projects.html) or [Pricing](./pages/pricing.html) | Keep the visible text and the values used by the script in sync.   |
| Shared component         | [Stylesheet](./styles/style.css) and affected HTML files             | Check the narrowest layout and keyboard focus.                     |
| Interaction              | [Site script](./scripts/app.js)                                      | Open a page without the component as well as one that uses it.     |
| Search or share copy     | The page's `<head>`                                                  | Compare the title, description, card metadata and structured data. |

Use the [content guide](./docs/CONTENT_MANAGEMENT.md) for examples. Keep sample shipments and contact details fictional. Use descriptive alternative text for new photographs and record the source of any new asset in the pull request.

## Review and submit

Run the relevant [browser checks](./docs/TESTING.md). For example, a new ocean project should appear under **Ocean Freight** and **All Projects**, then disappear under the other three filters.

Before opening a pull request, review the files you intend to commit.

```bash
git status --short
git diff --check
git diff
```

Describe the problem, list the affected pages and include the steps you used to verify the result. For a layout change, include the viewport widths you checked. Report sensitive findings through the [security reporting process](./SECURITY.md).
