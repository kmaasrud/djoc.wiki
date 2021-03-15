The choice of Markdown was a simple one; the creator of Markdown, [John Gruber](https://daringfireball.net/projects/markdown/syntax#philosophy), puts it best himself:

> Markdown is intended to be as easy-to-read and easy-to-write as is feasible. Readability, however, is emphasized above all else. A Markdown-formatted document should be publishable as-is, as plain text, without looking like it’s been marked up with tags or formatting instructions.

This is at the heart of most of my choices when creating KODB, and I'm sure the same applies for [John MacFarlane](https://johnmacfarlane.net/) when he made the canonical additions that make Pandoc Markdown.

But why yet another Markdown flavor? Well, the goals of Pandoc, and subsequently of KODB, is to produce a more complex output than a simple HTML page. To conform with the abovementioned philosophy, writing inline HTML or TeX (although permitted), is simply not good enough. Thus, a few additions are needed, but should come as second nature to those already familiar with Markdown.

This wiki contains a slightly modified copy of [Pandoc's User Guide](https://pandoc.org/MANUAL.html#pandocs-markdown) which also specifies conventions and changes I've made.