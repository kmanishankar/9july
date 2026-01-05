## 2024-07-16 - Semantic HTML for Search Forms

**Learning:** Found a search input nested inside an anchor `<a>` tag. This is an anti-pattern that breaks accessibility for keyboard users and screen readers. A semantic `<form>` element is the correct and robust solution.

**Action:** When implementing search or any other user input, always use a `<form>` element with a clear `action` and `method`. Interactive elements like search buttons should be `<button type="submit">`, not just images or links. All inputs must have a corresponding `<label>`.
