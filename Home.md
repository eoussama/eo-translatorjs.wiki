# EO TranslatorJS

## Origin

What started as a quirky, fast, and slightly inefficient way to work out a translation solution for a static site evolved into a serious attempt to polish and publish a dependable tool for browser web content translation. As of the v3.0.0 release, a big influence of what makes EO TranslatorJS what it is was [ngx-translate](https://github.com/ngx-translate/core).

## Use case

In most cases, all you need is a dictionary object and a function call.

Something that scares people away from using most other libraries is their unnecessary complexity — after all, we use libraries to avoid that excessive pain. EO TranslatorJS operates on very minimalistic controls. All you need to do is instantiate a translator object and set it for work.

```js
const translator = new EOTranslator(dictionary, language);
```

| `dictionary` _(required)_ | `language` _(optional)_ |
|---|---|
| A plain object containing all translation keys grouped by language code. | A string representing the default language. If omitted, the document's `lang` attribute is used; otherwise defaults to `"en"`. |

## Installation

### npm / pnpm / yarn

```bash
npm install eo-translatorjs
# or
pnpm add eo-translatorjs
# or
yarn add eo-translatorjs
```

### Browser (script tag)

```html
<script src="eo-translatorjs.min.js"></script>
```

## Quick example

```js
const dict = {
  en: { greeting: "Hello!" },
  fr: { greeting: "Bonjour!" },
  es: { greeting: "Hola!" },
};

const translator = new EOTranslator(dict, "en");

translator.translate("greeting");                    // → "Hello!"
translator.translate("greeting", { lang: "fr" });   // → "Bonjour!"
```

For the full API reference see the [**API Documentation**](V3-Documentation) wiki page.
