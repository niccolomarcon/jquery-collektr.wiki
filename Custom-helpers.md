If you have created [your own template](https://github.com/niccolomarcon/jquery-collektr/wiki/Custom-template), probably you will want to register some helpers. To accomplish this simply pass to ```customHelpers``` a function with the registration of the helpers.

```javascript
$("#placeholder").Collektr({
  token: "your_API_token",
  selector: "slug_or_id_of_your_board",
  templateURL: "path/to/my/customTemplate.html",
  customHelpers: function(){

    Handlebars.registerHelper('myAwesomeHelper', function(options) {
      return options.fn(this);
    });

  }
});
```
You can also rewrite [our helpers](https://github.com/niccolomarcon/jquery-collektr/wiki/Built-in-helpers) if you want.

[DEMO](http://niccolomarcon.github.io/jquery-collektr/custom.html)