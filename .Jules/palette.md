## 2024-05-20 - Fixing the "Input-Inside-Anchor" Anti-Pattern

**Learning:** Found an anti-pattern where an `<input type="text">` was wrapped in an `<a>` tag. This breaks accessibility (screen readers announce it as a link, not a search field) and functionality (users can't submit with "Enter"). It's a critical bug disguised as a minor layout choice.

**Action:** When a search input is required, always use a proper `<form>` element with `action` and `method` attributes. The search button should be a `<button type="submit">`, not an `<img>` or `<a>`. This ensures semantic HTML, keyboard accessibility, and predictable behavior.
