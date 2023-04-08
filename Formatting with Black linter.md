# Formatting

As of April 2023, we are trying to introduce linters and formatters to this repo.

Currently the only linter/formatter we’re using is [Black](https://black.readthedocs.io/en/stable/), an formatter also used by Django [internally](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/). However, since we aren’t sure about the choice yet, we haven’t yet formatted all code, which has lead to confusion. Currently, if you add new files, format them, if you edit files, it depends.

Current it has a line length of 119, since the default of 88 cut off too many lines.

## Usage & plugins of Black

### CLI

```
black <file you want to format>
``` 

You might need to install requirements/dev.txt.

### GitHub CI & Reviewdog

Currently configured to leave review-comments on unformatted code, might be too verbose.
The test also returns an error if the files that are changed in that pull request aren’t formatted correctly. If we decide on formatting all our code, this test might become compulsory.

### IDE & editor plugins

#### Visual Studio Code

Has a plugin called `ms-python.black-formatter` which formats code, but the default plugin also supports formatting using black if you change the settings, e.g. `"python.formatting.provider": "black",`.

#### git pre-commit hook
Black does support [this](https://black.readthedocs.io/en/stable/integrations/source_version_control.html), however, since a lot of our code is currently not formatted, it didn’t seem like a good idea to introduce it. 
