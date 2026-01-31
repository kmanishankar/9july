## 2025-05-14 - Avoiding layout shift on focus/hover
**Learning:** Using 'border' for hover or focus states can cause layout shifts if the border width changes. 'outline' is a better alternative as it doesn't affect the element's box size.
**Action:** Always prefer 'outline' or 'box-shadow' for interactive states to maintain layout stability.

## 2025-05-14 - Semantic Search Forms
**Learning:** Wrapping an input in an anchor tag is an accessibility anti-pattern. A proper <form> with a submit button is necessary for keyboard users to submit search queries using the 'Enter' key.
**Action:** Convert search links to semantic <form> elements with appropriate 'action' and 'method' attributes.
