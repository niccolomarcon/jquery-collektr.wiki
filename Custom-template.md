Probably you have developed an awesome design for your site and you want to use the same style for your board. Here's how to do.

**NOTE** This plugin uses [Handlebars.js](https://github.com/wycats/handlebars.js/) as template system so if you do not know how Handlebars.js works, please look his documentation.

First you have to create a template in a separate page. Here is the boilerplate:
```html
{{#each this}}
  <div class="new collektr-entry">
  <!-- here you can design your card -->
  </div>
{{/each}}
```
Inside that div you can do whatever you want to render the [card's properties](https://github.com/niccolomarcon/jquery-collektr/wiki/Card's-properties) that you have chosen to show. **DO NOT** change the classes of the div, they are used by masonry. If you delete them masonry will not render you cards.

After you have designed your card, write in the ```templateURL``` option the path of your template
```javascript
$("#placeholder").Collektr({
  token: "your_API_token",
  selector: "slug_or_id_of_your_board",
  templateURL: "path/to/your/customTemplate.html"
});
```

[DEMO](http://niccolomarcon.github.io/jquery-collektr/custom.html)