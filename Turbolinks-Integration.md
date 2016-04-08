In order to use Medium Editor with Turbolinks, do the following:

- Remove Medium Editor before the page loads.
- Re-attach on page load.
So:
```javascript
var all_medium_editors = null;

$(document).on('turbolinks:before-render', function(){
    if(all_medium_editors != null) {
        all_medium_editors.destroy()
    }
})

$(document).on('turbolinks:load', function(){
    all_medium_editors = new MediumEditor('.editable', {
        // options go here
    });
})
```

[Solution](https://github.com/marjinal1st/medium-editor-rails/issues/5#issuecomment-207447731) by [rubentrf](https://github.com/rubentrf).