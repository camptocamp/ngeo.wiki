## Lit element / HTML
Integration with AngularJS
## State RXJS
TODO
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
import i18n from 'i18next';
html`${i18n.t("Loading themes, please wait...")}`
```

Plural in the JavaScript(WebComponent):
```js
import i18n from 'i18next';
html`${i18n.t("Loading {{count}} themes, please wait...")}`
```
## TypeScript
TODO
## Service migration
TODO
## Simplified API
Config
State
Map

TODO
## Separate build
TODO
## Component extension
TODO
## Example / StoryBook
Chromatic
TODO
## Tests
TODO
