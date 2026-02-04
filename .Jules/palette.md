## 2024-05-24 - [Search Form Accessibility]
**Learning:** Wrapping an <input> field within an <a> tag is an accessibility anti-pattern that breaks keyboard submission (e.g., 'Enter' key) and confuses screen readers. It also causes unpredictable click behavior.
**Action:** Always use a semantic <form> element with appropriate method and action attributes for search inputs. Use a button for submission and ensure all elements have ARIA labels if they are icon-only.
