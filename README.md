# Identity Python Documentation Template

A reusable sphinx documentation setup for Identity Python projects. It gives every repository the same structure and publishes versioned documentation to GitHub Pages automatically on each release.

## Using the template
- Run `cookiecutter gh:Nanyonga-Rahmahs/idpy-docs-template` in your project
- Copy the template files into your project
- Put your documentation in docs folder
- Add new pages as files in the docs folder and reference them in index.md for example in the `toctree`
- Build locally

```
make setup (Creates the virtual environment and installs dependencies)
make html (builds the current documentation)
make docs (builds every tagged version)
```

## How the CI Behaves

| Event | What runs | Published |
|-------|-----------|-----------|
| Pull request | make html | No |
| Push | make html | No |
| Release published | make docs | Yes, to GitHub Pages |

## One time Repository Setup
Each repository needs these settings:

- Enable GitHub Pages. Settings &rarr; Pages &rarr; GitHub Pages &rarr; Build and deployment &rarr; Source: GitHub Actions.
- Allow tag deployments. Settings &rarr; Environments &rarr; Deployment branches and tags &rarr; add a tag rule matching your release tags
(for example v*). Without it the deployment is rejected with "Tag is not allowed to deploy to github-pages".
- Keep a consistent tag format. Release tags should match the rule above.
- Projects that tag without a v prefix need a different pattern.

## Requirements for each version
- A tag only appears in the site if its repository layout contains docs/conf.py
- Older versions without it are skipped

## Assumptions
The template makes a few assumptions for projects that use it

### Documentation source
Projects keep their documentation in the docs folder

### Project dependencies
The make setup target reads and installs the documentation dependencies from the `pyproject.toml ` file as dev extra

### Autodoc2
The autodoc2 extension documents the project's API but reads it from the src folder, docs folder and tests folder.
Projects can adjust these paths accordingly however the folders need to have `__init__.py` file
