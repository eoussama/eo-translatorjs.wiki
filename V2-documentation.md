# V2 Documentation

> ⚠️ **Legacy notice** — This page exists for historical reference only. It documents the original v2 API which has been entirely superseded by the v3 rewrite. For current usage see the [Home](Home) page and the [API Documentation](V3-Documentation) wiki page.

---

## How did it work?

Translator JS v2 did not depend on any external APIs or resources. It required you to create a dictionary object containing the words and sentences you wanted to translate alongside their respective translations, then target the whole page or a specific section. Only elements carrying the class `trnsjs` would be translated.

## Syntax

```js
const translator = new Translator(dictionary, localLanguage);
```

| `dictionary` | `language` |
|---|---|
| An object containing all terms and their respective translations. | The code of the base language. Defaulted to `"en"` for English. |

## Dictionary format

Unlike the v3 format where the top level is the language key, in v2 the **top level was the translatable string** and each language was nested inside it:

```js
const dict = {
  "Hello, world!": {
    en: "Hello, world!",
    es: "Hola, el mundo!",
    fr: "Bonjour, le monde!",
  },
  Home: {
    en: "Home",
    es: "Inicio",
    fr: "Accueil",
  },
};
```

## Usage

Include the script in your HTML:

```html
<script src="translate.js"></script>
```

Create the dictionary and instantiate a translator:

```js
const translator = new Translator(dict, "en");
```

Translate the page to French:

```js
translator.translate("fr");
```

Mark the elements you want to translate with the class `trnsjs`:

```html
<h1 class="trnsjs">Hello, world!</h1>
<nav>
  <ul>
    <li><a href="#" class="trnsjs">Home</a></li>
  </ul>
</nav>
```

To translate only a specific section of the page, pass it as the first argument:

```js
translator.translate("fr", document.querySelector("nav"));
```

To check whether a language is supported by your dictionary:

```js
translator.isValidLanguage("fr"); // → true or false
```

---

## What changed in v3?

| Aspect | v2 | v3 |
|---|---|---|
| Dictionary structure | Top level = translatable string, nested = language | Top level = language, nested = translation key |
| DOM marking | CSS class `trnsjs` | HTML attribute `eo-translator` |
| Constructor | `new Translator(dict, lang)` | `new EOTranslator(dict, lang)` |
| Translate method | `translator.translate(lang)` | `translator.translate(key, options?)` |
| Nested keys | Not supported | Supported via dot notation (`"a.b.c"`) |
| Parameter interpolation | Not supported | Supported via `{placeholder}` tokens |
| DOM element translation | `translateElement()` not available | `translateElement(el, lang?)` |
| Full DOM translation | `translator.translate(lang)` | `translator.translateDOM(container?, lang?)` |
| Runtime CRUD | Not supported | `add(lang, key, value)` / `remove(lang, key)` |
| Module formats | Browser only | Browser, CommonJS, AMD |
