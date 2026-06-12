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
| `language` | `string` | ✗ | Default language. Falls back to the document `lang` attribute, then `"en"` |

**Throws:**
- `Error` — dictionary is not a plain object
- `TypeError` — language is not a string
- `Error` — language key does not exist in the dictionary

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

Throws if the assigned value is not a plain object.

---

### `language`

Get or set the active language at runtime.

```js
// Get
console.log(translator.language); // "en"

// Set
translator.language = "fr";
```

Throws if the value is not a string or does not exist in the dictionary.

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
| `eo-translator` | ✅ | The translation key |
| `eo-translator-fallback` | ✗ | Fallback text when the key is not found |
| `eo-translator-params` | ✗ | Valid JSON object of interpolation parameters |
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

Passing `null` or an element without the `eo-translator` attribute is a safe no-op.

---

### `translateDOM(container?, lang?)`

Translates **all** `[eo-translator]` elements within a container in one call. When called without arguments, scans the entire `document`.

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

Adds or updates a translation entry. Supports dot notation. Creates the language group automatically if it does not exist.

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

Removes a translation entry. Supports dot notation. Does nothing if the language or key does not exist.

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

Use `{placeholder}` tokens in translations and supply values via `options.params` or the `eo-translator-params` attribute.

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

EO TranslatorJS supports three module environments:

```js
// CommonJS (Node.js)
const EOTranslator = require("eo-translatorjs");

// AMD
define(["eo-translatorjs"], function (EOTranslator) { /* … */ });

// Browser global (script tag)
// EOTranslator is available on window after including the script
