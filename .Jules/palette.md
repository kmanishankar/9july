## 2025-05-14 - [Layout Shifts and Semantic Search]
**Learning:** Changing font-size or border-width on hover triggers layout shifts that are visually jarring. Semantic search forms (using <form> and <input name="q">) are essential for both accessibility and basic functionality (supporting Enter key to submit).
**Action:** Use 'outline' or 'box-shadow' for focus/hover states instead of 'border' if the width changes. Always use <form> for search inputs instead of wrapping them in anchors.

## 2025-05-14 - [Iframe Accessibility]
**Learning:** Screen readers rely on 'title' attributes for iframes to identify their content. Unique and descriptive titles are necessary when multiple iframes (like YouTube embeds) are on the same page.
**Action:** Always provide a unique 'title' for each <iframe> element.
