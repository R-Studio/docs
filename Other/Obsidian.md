# Obsidian
## Configurations
### Change the Width of Editor- & "Preview-View
- Create a custom CSS snippet (I named it _wider.css_) with following CSS-content and save it in `.obsidian/snippets`:
```css
/* width of content editor */
.markdown-source-view.mod-cm6.is-readable-line-width:not(.is-rtl) .cm-contentContainer {
    max-width: 1000px;
    margin-right: auto;
}

.markdown-source-view.mod-cm6.is-line-wrap.is-readable-line-width .cm-content {
    max-width: 1000px;
}

.markdown-source-view.mod-cm6.is-line-wrap.is-readable-line-width .cm-line:not(.HyperMD-table-row) {
    max-width: 1000px;
}


/* width of content preview-view */
.markdown-preview-view.is-readable-line-width .markdown-preview-sizer {
    max-width: 1000px;
    margin-left: auto;
    margin-right: auto;
}

.markdown-source-view.is-readable-line-width .CodeMirror {
    max-width: 1000px;
}
```
- Enable your custom CSS in the Obsidian settings (OPTIONS -> Appearance -> CSS snippets -> wider): 
  ![CSS Snippet "wider"](../zz/images/obsidian_css_snippet_wider.png)



## Community Plugins
![](../zz/images/obsidian_plugins.png)