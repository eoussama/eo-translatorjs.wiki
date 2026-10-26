# V3 Documentation

> This is the current stable API. For installation instructions see the [Home](Home) page.

---

## Constructor

```js
new EOTranslator(dictionary, language?)
```

| Parameter | Type | Required | Description |
|---|---|---|---|
| `dictionary` | `object` | ✅ | Plain object with language codes as top-level keys |
| `language` | `string` | ✗ | Default language. When omitted, the first of the document `lang` attribute and `"en"` that the dictionary has, then the dictionary's first language |

Any language is accepted while the dictionary is empty, like setting `language` on an empty dictionary.

**Throws:**
- `Error` — dictionary is not a plain object
- `TypeError` — language is not a string
- `Error` — language key does not exist in a non-empty dictionary

```js
const dict = {
  en: { greeting: "Hello!" },
  fr: { greeting: "Bonjour!" },
  es: { greeting: "Hola!" },
};

const translator = new EOTranslator(dict, "en");
```

---

## Properties

### `dictionary`

Get or replace the active translation dictionary at runtime.

```js
// Get
console.log(translator.dictionary);

// Set
translator.dictionary = {
  en: { home: "Home" },
  fr: { home: "Maison" },
};
```

Throws if the assigned value is not a plain object. When the new dictionary lacks the active language, the language falls back to the default one, picked as in the constructor.

---

### `language`

Get or set the active language at runtime.

```js
// Get
console.log(translator.language); // "en"

// Set
translator.language = "fr";
```

Throws if the value is not a string, or if it does not exist in a non-empty dictionary. The empty string is always accepted.

---

### `languages` _(read-only)_

Returns an array of all language keys present in the dictionary.

```js
const dict = { en: {}, fr: {}, es: {} };
const translator = new EOTranslator(dict, "en");

console.log(translator.languages); // ["en", "fr", "es"]
```

---

## Methods

### `translate(key, options?)`

Translates a key in the active (or specified) language. Supports dot notation for nested keys.

| Parameter | Type | Description |
|---|---|---|
| `key` | `string` | Translation key. Use dot notation for nested keys (`"section.title"`) |
| `options.lang` | `string` | Override the active language for this call only |
| `options.fallback` | `string` | Value returned when the key is not found. Defaults to the key itself |
| `options.params` | `object` | Interpolation values for `{placeholder}` tokens |

Throws a `TypeError` when the key is not a string.

The fallback is returned when the language or key does not exist, when a nested key goes through something that is not an object, when the key names an inherited property such as `constructor`, and when the translation is `null`, `undefined`, `false`, an empty string, a namespace object, an array or a function. Numbers, bigints and `true` are converted to strings. Empty fragments in a key are ignored.

```js
const dict = {
  en: {
    greeting: "Hello, {name}!",
    nav: {
      home: "Home",
      about: "About",
    },
  },
  fr: {
    greeting: "Bonjour, {name}!",
  },
};

const translator = new EOTranslator(dict, "en");

// Basic
translator.translate("nav.home");
// → "Home"

// With parameters
translator.translate("greeting", { params: { name: "Luffy" } });
// → "Hello, Luffy!"

// Language override (does not change the default)
translator.translate("greeting", { lang: "fr", params: { name: "Luffy" } });
// → "Bonjour, Luffy!"

// Missing key — returns the key itself
translator.translate("nav.missing");
// → "nav.missing"

// Missing key — custom fallback
translator.translate("nav.missing", { fallback: "N/A" });
// → "N/A"
```

---

### `translateElement(element, lang?)`

Translates the content of a single DOM element. The element must carry the `eo-translator` attribute.

**HTML attributes:**

| Attribute | Required | Description |
|---|---|---|
| `eo-translator` | ✅ | The translation key. When empty, the element's text is used as the key and stored in the attribute, so the element can be translated again |
| `eo-translator-fallback` | ✗ | Fallback text when the key is not found |
| `eo-translator-params` | ✗ | JSON object of interpolation parameters. Invalid JSON and JSON that is not an object are ignored |
| `eo-translator-html` | ✗ | `"true"` to write `innerHTML` instead of `textContent` |

**Basic usage:**

```html
<span id="hello" eo-translator="greeting" eo-translator-params='{"name":"Luffy"}'></span>
```

```js
const dict = { en: { greeting: "Hello, {name}!" } };
const translator = new EOTranslator(dict, "en");

translator.translateElement(document.getElementById("hello"));
// <span ...>Hello, Luffy!</span>
```

**HTML rendering:**

```html
<span id="hello" eo-translator="greeting" eo-translator-html="true"></span>
```

```js
const dict = { en: { greeting: "Hello, <b>World</b>!" } };
const translator = new EOTranslator(dict, "en");

translator.translateElement(document.getElementById("hello"));
// <span ...>Hello, <b>World</b>!</span>
```

> Only enable `eo-translator-html` for translations you trust: they are written to the page as HTML.

Passing `null` or an element without the `eo-translator` attribute is a safe no-op.

---

### `translateDOM(container?, lang?)`

Translates **all** `[eo-translator]` elements within a container in one call, and the container itself when it carries the `eo-translator` attribute. Markup produced by an `eo-translator-html` translation is not translated again. When called without arguments, scans the entire `document` (browser only; a no-op on the server).

```js
// Translate the whole document
translator.translateDOM();

// Translate a specific container
translator.translateDOM(document.getElementById("app"));

// Language override
translator.translateDOM(document.getElementById("app"), "fr");
```

---

### `add(lang, key, translation)`

Adds or updates a translation entry. Supports dot notation. Creates the language group automatically if it does not exist, and replaces any translation that is in the way of a nested key. Only the dictionary's own entries are followed or changed, so keys such as `__proto__` are stored as regular translations and never reach `Object.prototype`. Throws a `TypeError` when the language or the key is not a string.

```js
const dict = { en: { tr1: "Translation 1" } };
const translator = new EOTranslator(dict, "en");

// Add a new top-level key
translator.add("en", "tr2", "Translation 2");

// Update an existing key
translator.add("en", "tr1", "Updated translation 1");

// Add a nested key — intermediate objects are created automatically
translator.add("fr", "menu.home", "Accueil");

// Add to a new language
translator.add("ar", "greeting", "مرحباً");
```

---

### `remove(lang, key)`

Removes a translation entry. Supports dot notation. Does nothing if the language or key does not exist. Throws a `TypeError` when the language or the key is not a string.

```js
// Remove a top-level key
translator.remove("en", "tr2");

// Remove a nested key
translator.remove("fr", "menu.home");

// Safe no-op — language does not exist
translator.remove("de", "greeting");
```

---

### `isValidLanguage(lang)`

Returns `true` when the given string is a top-level key in the dictionary.

```js
const dict = { en: {}, fr: {} };
const translator = new EOTranslator(dict, "en");

translator.isValidLanguage("fr");  // → true
translator.isValidLanguage("ar");  // → false
```

---

## Nested keys

Use dot-separated strings to organise translations into namespaces.

```js
const dict = {
  en: {
    nav: {
      home: "Home",
      about: "About us",
    },
    footer: {
      copyright: "© 2024 Example Inc.",
    },
  },
};

const translator = new EOTranslator(dict, "en");

translator.translate("nav.home");          // → "Home"
translator.translate("nav.about");         // → "About us"
translator.translate("footer.copyright");  // → "© 2024 Example Inc."
translator.translate("nav.missing");       // → "nav.missing"
```

---

## Parameter interpolation

Use `{placeholder}` tokens in translations and supply values via `options.params` or the `eo-translator-params` attribute. Every occurrence of a placeholder is replaced in a single pass, names are matched literally, and values are inserted as they are: a `$&` or `$1` in a value is not a replacement pattern, and a `{placeholder}` in a value is not replaced.

```js
const dict = {
  en: {
    greeting: "Hello, {first} {last}!",
    score: "You scored {points} points.",
  },
};

const translator = new EOTranslator(dict, "en");

translator.translate("greeting", { params: { first: "Monkey", last: "D. Luffy" } });
// → "Hello, Monkey D. Luffy!"

translator.translate("score", { params: { points: 42 } });
// → "You scored 42 points."
```

---

## Module formats

EO TranslatorJS supports these module environments:

```js
// ES modules
import EOTranslator from "eo-translatorjs";

// CommonJS (Node.js): require returns the class itself
const EOTranslator = require("eo-translatorjs");

// AMD (dist/index.umd.js)
define(["eo-translatorjs"], function (EOTranslator) { /* … */ });
```

```html
<!-- Browser global (dist/index.iife.js): EOTranslator is defined on window -->
<script src="https://cdn.jsdelivr.net/npm/eo-translatorjs@3/dist/index.iife.js"></script>
```

## TypeScript

The type declarations ship with the package. The dictionary and option types are exported on the class's namespace:

```ts
import EOTranslator from "eo-translatorjs";

const dict: EOTranslator.TDictionary = { en: { greeting: "Hello" } };
const options: EOTranslator.TTranslateOptions = { lang: "en" };
```

---

## More

Guides, live demos and the generated API reference: **https://eo-translatorjs.ouss.es**
