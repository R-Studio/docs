# Material for MkDocs
*[Material for MkDocs](https://github.com/squidfunk/mkdocs-material) is a theme for [MkDocs](https://www.mkdocs.org/), a static site generator geared towards (technical) project documentation.*


## Creating & Publishing on GitHub Pages
*In the following documentation, I show you how to set up Material for MkDocs in GitHub, automate the deployment with GitHub Actions and host it on GitHub Pages.*


### Create a GitHub Repository
Create a GitHub Repository and add following directories and files:

- .github
	- workflows
		- ci.yml
- docs
	- index.md
- mkdocs.yml


#### Configure Permissions for GitHub Actions
In your GitHub Repository go to **Settings -> Actions -> General** and configure following under **Workflow permissions**:

![](attachments/material-for-mkdocs-github-pages-settings.png)


### Files
*Create following files and directories inside your Git repository.*

#### .github/workflows/ci.yml
Using [GitHub Actions](https://github.com/features/actions) you can automate the deployment of your project documentation. At the root of your repository, create a new GitHub Actions workflow, e.g. `.github/workflows/ci.yml`, and copy and paste the following contents:
```yaml
name: ci 
on:
  push:
    branches:
      - master 
      - main
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-python@v2
        with:
          python-version: 3.x
      - run: pip install mkdocs-material 
      - run: mkdocs gh-deploy --force
```
*Now, when a new commit is pushed to either the `master` or `main` branches, the static site is automatically built and deployed. Push your changes to see the workflow in action.*


#### docs/index.md
The directory `docs` is to store all your Markdown files and `index.md` is your homepage.


#### mkdocs.yml
All the Material for MkDocs configurations are in `mkdocs.yml`. Here is an example with some useful `features`, `plugins` and `markdown_extensions`:
```yaml
# Project information
site_name: My Docs
site_author: Robin Hermann
site_description: >-
  This is only for testing Material for MkDocs.
  Thanks to Squidfunk for this awesome project!

# Configuration
theme:
  name: material
  features:
    - navigation.indexes
    - navigation.top
    - navigation.tracking
    - search.highlight
    - search.share
    - search.suggest

# Plugins
plugins: 
  - search
  - tags
  - git-revision-date-localized:
      enable_creation_date: true

# Extensions
markdown_extensions:
  - meta
  - pymdownx.highlight:
      anchor_linenums: true
  - pymdownx.inlinehilite
  - pymdownx.snippets
  - pymdownx.superfences
  - pymdownx.tasklist:
      custom_checkbox: true
  - pymdownx.smartsymbols 
```


### Custom Domain
Add CNAME file under `/docs` with your custom domain name. ([Doku](https://docs.github.com/de/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site))

- [ ] #todo Dokumentation finalisieren



## Plugins
If you want to add/enable some plugins that are not enabled by default (for example the [tags plugin](https://squidfunk.github.io/mkdocs-material/setup/setting-up-tags/#built-in-tags-plugin)) then you have to re-add the built-in plugins, that are enabled by default, to `mkdocs.yml` (for example the built-in [search plugin](https://squidfunk.github.io/mkdocs-material/setup/setting-up-site-search/#built-in-search-plugin)). Otherwise the built-in plugins are disabled.



## Custom CSS
You can also override CSS styles with your own custom CSS. For this you have to add your CSS files in `mkdocs.yml`:
```yaml
# Custom CSS
custom_css:  
  - stylesheets/custom.css
```

In my example I want a wider "content area" and remove the Git-Repo info box `custom.css`:
```css
/* make content area wider */  
.md-grid {  
    max-width: 1800px;  
  }  
  
/* remove Git repo infobox in the top right corner */  
.md-header__source {  
  display: none;  
}
```

