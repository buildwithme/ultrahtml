---
"ultrahtml": patch
---

Keep the text just before a comment when parsing. `<p>a<!-- -->b</p>` no longer loses the `a`.
