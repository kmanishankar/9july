## 2025-05-14 - [Layout Stability and Semantic Search]
**Learning:** Using 'border' for hover states on inputs causes layout shifts that feel broken. 'outline' is a better alternative as it doesn't affect dimensions. Also, wrapping inputs in 'a' tags is a major accessibility anti-pattern that breaks form submission.
**Action:** Always prefer 'outline' or 'box-shadow' for hover/focus states to maintain layout stability. Ensure search bars use semantic 'form' elements.
