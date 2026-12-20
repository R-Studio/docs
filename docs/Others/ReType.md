# ReType
## Custom CSS
Since ReType v2.x it is possible to add custom CSS snippets to override some CSS definitions.

### Changing max-width of the Content Section
To changing the max-width of the your ReType instance all you have to do is following (example):

- Add a folder *_includes* to your root path
- Create a file *head.html* in *_includes* and add following content:
```html
<style>
    .container {
        max-width: 2000px;
    }
</style>
```
*-> More information's in this [GitHub discussion](https://github.com/retypeapp/retype/discussions/294).*

