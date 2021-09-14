## Lit element / HTML
TODO

### Integration with AngularJS
The attribute are a little bit renamed
`ng-on-close-panel="mainCtrl.ngeoAuthActive = $event.detail"` => Code called, then the `close-panel` is dispatched from the component
`ng-prop-login_info_message="mainCtrl.loginInfoMessage"` => set the `loginInfoMessage` of the WebComponent with custom object.

## Store RXJS

A store, not a state. Mainly based on https://rxjs.dev/api/index/class/BehaviorSubject, a multicasted observable with a default value. But There are other "Subject" possibilities.
Works well and without bad surprise. Easy to access, easy to set.
The code must be simple. One set function should emit one thing.
The integrity of a stored value must be well checked by the store.
RXJS offer a lot of operators to play with Observable (see https://rxmarbles.com). From experience, it's better not to use too much of them (the code becomes quickly hard to follow and to change).

## I18n
Evaluate i18next and lit-localize
Choice for i18next because with lit-localize we can’t translate text out of the component, and we need to translate some part of the HTML like the page title.

Translate the tag content in the HTML:
```html
<title data-i18n="Alternative Desktop Application">GeoMapFish</title>
```

Translate a tag attribute in the HTML:
```js
<button data-i18n="[tooltip]Draw and Measure"/>
```

Translate just a string in the HTML: Not possible

Translate just a string in the JavaScript(WebComponent):
```js
import i18next from 'i18next';
html`${i18next.t("Loading themes, please wait...")}`
```

Plural in the JavaScript(WebComponent):
```js
import i18next from 'i18next';
const i18nextConf = {count: themes.length};
html`${i18next.t("Loading {{count}} themes, please wait...", i18nextConf)}`
```
But this can't be used because it breaks the English translating who actually is in the sources...
Same issue for context: https://www.i18next.com/translation-function/context

## TypeScript
We choose TypeScript to write the new component as it's largely accepted by `lit-element`, `lit-element` itself is written in TypeScript.
Other motivation is that we get some limitations in typing in the JSdoc.

## Service migration
TODO

## Simplified API / Separate build
We provide the following element throw a Singleton available in `window`, then we can access to the in a separate build.
In this way, by default the HTML page will be compiled by the ngeo build (not modifiable in the project).

### Config
TODO

### Store
TODO

### OpenLayers Map
TODO

## Component extension
TODO

## Example / [StoryBook](https://storybook.js.org/)
We will use StoryBook for the new examples
StoryBook is more than providing the example, with that, we can also do test and review with [Chromatic](https://www.chromatic.com/apps)
It make a little documentation of a web component
It will also a base for the tests

## Tests
TODO
