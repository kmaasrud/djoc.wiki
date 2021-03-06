<div align="center"><b>When using KODB, you should preferably follow a set of conventions - this is an opinionated document builder after all...</b></div>

<br>

You're of course allowed to write however the fuck you want, I'm not here to tell you otherwise, but I do want to accentuate the importance of agreeing on a set of norms. Not only is this advantageous to increase legibility and ease collaboration, but it also lessens the amount of issues that might arise and decreases complexity. Pandoc handles most of the Markdown parsing here, and it is ridiculously well-written, but to achieve a fully complete document workflow, I've added some additions here and there which are much more sensitive to bugs. If you find one, of course go ahead and [report it straight away](https://github.com/kmaasrud/kodb/issues), but for my own and other's sanity; stick to the conventions!

# Typesetting

- **Headings**
    
    Use [ATX headings](https://github.com/kmaasrud/kodb/wiki/Headings#atx-headers). KODB also enforces a double newline for hard linebreaks.

- **Code-blocks**

    Use fenced code-blocks (an exception can be made if you're writing a oneliner), and use backticks, like this:

    ````markdown
    ```language
    some code here
    ```
    ````