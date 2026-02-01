## 2025-05-14 - [Accessibility & Semantic HTML]
**Learning:** Wrapping an <input> field within an <a> tag is an accessibility anti-pattern that breaks keyboard submission (e.g., 'Enter' key) and confuses screen readers. It also makes interaction difficult as the link may trigger before the user can type.
**Action:** Always use a semantic <form> element with a proper submit button and <label> for search features.

## 2025-05-14 - [Visual Stability]
**Learning:** Changing properties like 'border-width' or 'font-size' on :hover causes jarring layout shifts as the element's box model changes.
**Action:** Use 'outline' or 'box-shadow' for hover/focus indicators, as they do not affect the layout. For text, consider 'text-decoration' or color changes instead of size changes.
