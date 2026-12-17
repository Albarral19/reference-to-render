---
name: reference-to-render
description: Designs and redesigns web interfaces using visual references and existing project components. Turns key design decisions into browser checks. Use for new screens or layout changes to websites, portfolios, and web applications.
---

# Reference to Render

Organize the screen around what users need to notice, decide, and do. Use references to guide the layout, and describe how to verify each decision on the rendered page.

## Understand the task

1. Read the request and review the current screen, related screens, and `DESIGN.md` if it exists. Identify the project's components, reusable styles, and existing behaviors.
2. Identify who uses the screen, what they need to see first, and which action completes their task. Establish what needs to work on mobile and desktop. For a small change, follow nearby patterns and review the affected area.
3. Make reversible visual decisions based on the project. Ask when the available information points to different priorities that would change the first section or the primary action, or when a required reference is missing. Explain how each option would change the screen and continue with work that can proceed in the meantime.

## Define the layout

Choose one primary reference to guide the layout. It can be a screenshot from the user, a related screen, or an interface built for a similar task. Add another reference only to resolve a specific decision, such as where to place filters or how to show an error. For a multi-step flow, look at what users see and do at each step. If you only have materials from the project, use them and state any assumptions that affect the layout.

Notice where the eye goes first, how the primary action stands out, and how spacing groups information. Adapt what you observe to the project's brand, content, and screen sizes. Decide what appears when the page opens and what users can reach through a secondary control. Describe the role of typography, color, backgrounds, images, and motion when they affect reading or interaction.

Record the decisions that matter most to the task. For each, describe an action or outcome you can check in the preview.

| Observation | Design rule | Application | How to check the preview |
| --- | --- | --- | --- |
| In an example queue, each item shows its deadline beside the link to its details. | Staff can spot an overdue order and open it from the same place. | Show the overdue status as text next to **View order** in each relevant row or list item. | On mobile, find the first overdue order, open its details, and confirm the order number matches. |
| Another screen leaves more room for results by collapsing the filters. | The queue comes first, and active filters stay visible. | Put the options under **Filter** and show an active-filter indicator on the list. | Apply a filter, close the options, check the list and the indicator, then clear the filter. |

Build a preview at the relevant widths using content you have permission to use or clearly labeled, representative sample data. Use a static sketch to compare layouts and an interactive preview to evaluate a flow or state change. If the request is for visual direction, deliver the preview and the decisions. If it includes implementation, continue through browser verification.

## Build and review the screen

Start with the project's components and styles. If a component is missing, check the library the project already uses before building it locally. Check the license, dependencies, and compatibility before incorporating external code.

- **Hierarchy.** Give the information or action that determines the next step more prominence. Use lists, tables, dividers, or spacing to show how items relate. Reveal secondary controls when they are useful and indicate when they are active.
- **Copy.** Write from the user's point of view. Explain what happened and what they can do next. Use distinct messages for a filter with zero results and a loading failure. When recovery is possible, offer the relevant action.
- **Style.** Keep elements that improve readability, communicate a state, support an interaction, or express the page's identity. Remove containers, labels, and effects that repeat information or compete with the task. Use text alongside color to identify states. Reserve activity indicators for real activity.

## Verify in the browser

Open the preview or route in the available browser. Use widths that matter for the project. If none are specified, start at 390 px and 1440 px, and also check the widths where the layout changes. Use existing project tests when available. Check the decisions you recorded against the rendered screen and complete the primary action from start to finish.

| Scenario | What to check |
| --- | --- |
| Mobile and desktop | The first piece of information and the primary action appear where expected. Controls and content stay accessible in both layouts, with no unintended horizontal scrolling. |
| Interactions and keyboard | The action produces the expected result. Controls have clear labels, a logical focus order, visible focus, and adequate touch targets. Check where focus returns after closing a panel. |
| Variable content | Long titles, large values, and long lists stay readable and leave controls accessible. Check contrast in the themes the project supports. |
| Empty and error states | The message explains the situation. If there is a way to recover, use the indicated control and confirm recovery works. |
| Loading and motion | Incoming data keeps the action in place while users try to use it. If the interface uses animation, check that it respects the reduced-motion preference. |

Test the scenarios that apply to the screen. Fix problems and repeat the affected checks. Deliver the preview or implementation with the key decisions, the widths and actions you checked, screenshots where helpful, and any pending checks. If a browser is unavailable, report the checks you completed and mark visual verification as pending.

## Example request

> Use Reference to Render to redesign the orders dashboard. Staff need to spot overdue orders as soon as the screen opens and view order details on mobile. Preserve the existing workflow and test the preview in the browser.
