## 2025-05-14 - Handling CRLF and Anti-patterns

**Learning:** Static HTML files may use CRLF line endings, which can break simple string matching in tools like `sed` if not accounted for. Additionally, the anti-pattern of wrapping an `<input>` in an `<a>` tag is common in low-quality HTML and severely breaks accessibility and keyboard interaction.

**Action:** Always check line endings (e.g., with `cat -e`) before performing automated replacements. Prioritize refactoring invalid HTML structures (like inputs in links) into semantic elements (like forms) to improve accessibility.
