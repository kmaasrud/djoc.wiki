A *section* in a KODB document is just a single Markdown file in the `src` directory, but that file should also represent only **one** single section of the document. A good rule of thumb is to start each section with a top level header (a single `#`), and only use subheaders below it. This ensures a consistent file structure that accurately depicts your document.

# Adding a section

To create a section, use the `add` command:

    kodb add <title of section>

This will add a Markdown file to your `src` directory with a header and filename corresponding to the supplied section title. To include spaces in your title, simply wrap it in quotes, for example `kodb add "Results and discussion"`. By default, every time the `add` command is run, the section is appended to the document. If you want to add a section to a specific position however, you need only supply the index of your desired position after the title, like this:

    kodb add <title of section> <index>

To get an overview of the document before adding a section at a specific position, see [Listing the document structure](https://github.com/kmaasrud/kodb/wiki/Listing-the-document-structure).

## Special sections

When adding a secion named either "Abstract" or "Appendix", it will be prepopulated with some formatting that reflect these special section types. Try it out, I'm sure you'll be delighted!

# Removing sections

To remove a section, run the following

    kodb remove <identifier>

Here, `<identifier>` can be either the index of the section you want to remove or the name of the section. See [Listing the document structure](https://github.com/kmaasrud/kodb/wiki/Listing-the-document-structure) for a description on how to get an overview of the project.