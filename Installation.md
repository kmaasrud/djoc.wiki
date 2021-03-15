KODB depends on [Pandoc](https://pandoc.org/) for parsing the Markdown documents and [Tectonic](https://tectonic-typesetting.github.io/) for producing the PDF output. Thus, they need to be installed and available in the PATH for KODB to work.

- Pandoc has lots of installation options for almost every platform. See [Installing pandoc](https://pandoc.org/installing.html) and follow the instructions for your platform.
- Tectonic is quite a young software and not as easy to install, but it should work for Windows, Mac and most Linux distributions. See [Installing Tectonic](https://tectonic-typesetting.github.io/en-US/install.html) and find the installation method best suited for you. (Quick-tip: On Windows, an older version of Tectonic is available on [Chocolatey](https://chocolatey.org/packages/tectonic))

When this is done make sure you have a working installation of Python (version 3 is required) and its package manager, PIP. Now you can do the final step and install KODB:

    pip install kodb

To verify that everything works correctly, run `kodb --check-dependencies`.