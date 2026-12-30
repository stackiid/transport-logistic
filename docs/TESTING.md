# Browser checks

Run the [local server](../README.md#getting-started) from the project root. Start with a desktop viewport around 1440 pixels wide and repeat the relevant checks at 390 pixels. Use fictional contact details.

## Navigation and layout

1. Open the home page and wait for the truck loader to disappear. Check the heading and the first call to action.
2. Open each link in the main navigation. Reload an internal page directly and use **Home** to return.
3. At phone width, open and close the menu. Inspect the toggle's `aria-expanded` value as it changes from `false` to `true` and back.
4. Scroll down the home page past 700 pixels. Check the progress bar and use the back-to-top control.
5. Follow the route through the four process steps. In the testimonial section, test both arrows and all three slide selectors. Moving the pointer into the carousel stops automatic advancement.

## Project filters

On [Projects](../pages/projects.html), wait for each transition to finish. Check the card labels as well as the count. **Air Freight** and **Warehousing** have the same number of cards.

| Selection     | Expected result        |
| ------------- | ---------------------- |
| All Projects  | Nine cards             |
| Road Freight  | Two road projects      |
| Ocean Freight | Three ocean projects   |
| Air Freight   | Two air projects       |
| Warehousing   | Two warehouse projects |
| All Projects  | All nine cards return  |

## Plans and questions

On [Pricing](../pages/pricing.html), switch to yearly billing and back. Check the amounts and period labels together.

| Plan       | Monthly | Yearly |
| ---------- | ------: | -----: |
| Starter    |    $249 | $2,499 |
| Growth     |    $699 | $6,999 |
| Enterprise |  Custom | Custom |

On [FAQ](../pages/faq.html), the first answer starts open. Select the second question to close the first. Select the second question again to collapse it. Check that only the visible answer's trigger reports `aria-expanded="true"`.

## Form behavior

1. Submit [Contact](../pages/contact.html) with empty fields. Check the name, email and shipment detail errors.
2. Enter a fictional name, `demo@example.com` and a sample shipment. Select **Ocean Freight** and submit.
3. Confirm that the form resets, the confirmation appears for about four seconds and the browser stays on the page. The Network panel should show no form submission.
4. Try a blank email and then a valid address on [Home](../index.html) and [Blog](../pages/blog.html). A valid entry clears the field. Neither newsletter form displays a confirmation.

## Motion and keyboard

Use `Tab` from the top of the page to reach **Skip to content**. Activate it and check that the main section comes into view. Check focus outlines and operate the FAQ buttons using `Enter` and `Space`.

Enable reduced motion in the operating system or browser tools and reload the home page. The loader should clear sooner and the route animation should stop. A known issue affects the home page heading and buttons. Their initial `opacity-0` class remains in effect when the entrance animation is skipped. Record the motion preference when reporting a blank hero.

For URL and image checks, follow the [deployment guide](./DEPLOYMENT.md#check-a-shared-link).
