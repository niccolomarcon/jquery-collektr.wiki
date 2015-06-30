Sometimes you may want to contain the board in a little div instead of let the plugin use all the page, like in this [DEMO](http://niccolomarcon.github.io/jquery-collektr/contain.html)

Here's what you have to do. It is very easy. In fact, all you have to do is change the dimension of the div where you apply the plugin.
```html
<div id="placeholder" style="width: 50%; height: 500px; overflow-y: scroll;"></div>
```
**NOTE** If you change the height of the div you need to set the ```fullScreen``` option to false. By doing this the plugin will know that he will have to track the scroll of the div. Also set ```overflow-y``` to ```scroll``` in the style.