To get started with a document, run

    kodb new <name>

to create a directory with the supplied name, containing the structure of a KODB document workspace. You can also run

    kodb init

to use the current working directory as a root of the document workspace. This command will create the following structure inside the workspace:

- `src/`: This directory will contain the Markdown-files that make up your project.
- `assets/`: This is a directory for all the assets needed by your document. This could be everything from figures to CSL styles.
- `kodb.yaml`: This is a YAML file that holds all your document's configuration. It serves the purpose as Pandoc's YAML file, but with some extensions specific to KODB.

KODB also makes a `references.bib` file in the `assets` directory for you to place your references in. See [Citation](https://github.com/kmaasrud/kodb/wiki/Citation) for more details on this.