# Reference to Render

An agent skill for designing and redesigning web interfaces. It turns a visual reference into layout decisions you can verify in a browser.

Use it for a new screen, a focused layout change, or a redesign of a website, portfolio, or web app.

## How to use it

Give your agent the [skill instructions](SKILL.md), describe what users need to do, and share a screenshot or an existing screen to guide the layout. If you have no reference, the agent can use patterns from your project.

> Use Reference to Render to redesign the orders dashboard. Staff need to spot overdue orders and open the right order on mobile. Keep the existing workflow and test it in the browser.

## From reference to browser check

For the orders dashboard, a reference might place deadlines beside each order link. The agent can adapt that pattern using the project's existing components.

| Decision | Browser check |
| --- | --- |
| Show “Overdue” beside “View order” so staff can act without relying on color. | On mobile, open the first overdue order and confirm its number matches the list. |
| Collapse filters to leave more room for orders. Keep active filters visible. | Apply a filter, close the panel, verify the results and indicator, then clear the filter. |

## What you get

- **Design direction** includes a preview and the reasoning behind the key layout decisions.
- **Implementation** adds the working screen and a report of the widths, interactions, and states tested, including any checks still pending.

Browser checks start at 390 px and 1440 px unless the project specifies other widths. They also cover layout breakpoints, keyboard navigation, variable content, and relevant loading, empty, and error states.
