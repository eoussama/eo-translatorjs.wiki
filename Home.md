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
| A plain object containing all translation keys grouped by language code. | A string representing the default language. If omitted, the first of the document's `lang` attribute and `"en"` that the dictionary has is used, then the dictionary's first language. |

## Installation

Requires Node.js 24 or later on the server. The package is written in TypeScript and ships ES module and CommonJS builds with type declarations.

### npm / pnpm / yarn

```bash
npm install eo-translatorjs
# or
pnpm add eo-translatorjs
# or
yarn add eo-translatorjs
```

The package is also published to GitHub Packages as `@eoussama/eo-translatorjs`.

### Browser (script tag)

```html
<script src="https://cdn.jsdelivr.net/npm/eo-translatorjs@3/dist/index.iife.js"></script>
```

This defines the `EOTranslator` class as a global. A UMD build (`dist/index.umd.js`) and a minified ES module (`dist/index.browser.mjs`) are available too.

> **Upgrading from 3.1.3 or earlier?** `dist/eo-translatorjs.js` and `dist/eo-translatorjs.min.js` no longer exist. See the [migration guide](https://eo-translatorjs.ouss.es/guide/migration).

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

The guides, live demos and the generated API reference are on the docs site: **https://eo-translatorjs.ouss.es**
