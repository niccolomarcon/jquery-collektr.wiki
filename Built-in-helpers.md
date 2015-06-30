Helpers are an awesome feature of [Handlebars.js](https://github.com/wycats/handlebars.js/), and we have wrote some helpers for our template. Even you can use them:

* ```{{#switchMedia this}}{{/switch}}``` With this switch the template insert some tag to render the media only if there is a media in the card
* ```{{#ifContent content}}<!--stuff-->{{/ifContent}}``` Render the text inside the ifContent only if there is content
* ```{{#parseLinks content}}{{/parseLinks}}```Instead of writing plain text, with this helpers urls inside the content will be changed in links
* ```{{#parseDate created_at}}{{/parseDate}}``` Change the date from ISO format to MMM d, y h:mm:ss a
* ```{{#ifImg content_type}}<!--stuff-->{{/ifImg}}``` The content inside ifImg is written only if content_type is 'image'