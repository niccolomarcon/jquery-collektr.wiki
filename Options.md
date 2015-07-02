This is the list of options(and their function) of the plugin. They are divided in three categories:
* _Main_ or fundamental options. If you do not se this options the plugin will not be able to load the content of your board
* _Customization_ options allow to change some properties of the plugin
* _Template_ options are used to modify the template of the cards


### Main
* ```token: string``` This is your API authentication token. You can find it [here](http://app.collektr.com/users/edit)
* ```selector: string``` This is the slug or the id of your board. If you open the page to manage the board you want to use you can see the slug in the URL of the page: app.collektr.com/boards/**slug**

### Customization
* ```columnNumber: integer //default is 5``` How many cards per row you want. Try to keep this between 1 and 10
* ```fullScreen: boolean //default is true``` If you do not want to allow the plugin to use all the page you need to turn this option false. Look [here](#contain-the-plugin) to learn how to do this properly.
* ```range: int_array //default is [0, 29]``` The range of cards the plugin will load the first time. Because of the way [Endless Scroll](https://github.com/fredwu/jquery-endless-scroll) works this range should be big enough to make the page(or the div) scrollable
* ```offset: integer //default is 20``` The number of cards the plugin has to load every time the user scrolls till the end of the page
* ```noScroll: boolean //default is false```Set this to true if you want to disable the infinity scroll.
* ```callback: function //default is null``` The function called after every fetch of data

### Template
* ```templateURL: string //default is "path/to/template.html"``` The path to the [Handlebars.js](https://github.com/wycats/handlebars.js/) template you want to use. See the [documentation](#custom-template) to create a template readable by the plugin.
* ```customHelpers: function //default is null``` Probably if you use a custom template you want to register some helper to make it works properly. See the [documentation](#custom-helpers) to learn more.