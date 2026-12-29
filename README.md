# @rr0/lang

[![npm](https://img.shields.io/npm/v/@rr0/lang)](https://www.npmjs.com/package/@rr0/lang)

A small **typed** translation library, where messages are plain objects that implement an interface. So the compiler
tells you when:

- you use a message that does not exist;
- you forgot to translate a message in some language.

It supports placeholders and plurals, with English and French grammars included.

## Installation

```shell
npm install @rr0/lang
```

This is an ES module, with its TypeScript declarations included.

> **Known issue in 0.1.13**: Node cannot import the package directly (`ERR_MODULE_NOT_FOUND … dist/fr/FrenchGrammar`),
> because of a missing file extension. It works when resolved by a bundler (Vite, for instance) or run with
> [tsx](https://tsx.is). For the same reason, TypeScript does not find `grammar_fr` with
> `"moduleResolution": "nodenext"`: use `"bundler"`.

## Usage

```ts
import { Translator, grammar_en, grammar_fr } from "@rr0/lang"

// 1. Declare your messages
interface MyMessages {
  found: string
}

// 2. Translate them: the compiler checks that none is missing
const messages_en: MyMessages = { found: "Found ${count} ${what:plural} in ${place}" }
const messages_fr: MyMessages = { found: "${count} ${what:plural} à ${place}" }

// 3. Create a translator for each language
const en = new Translator("en", grammar_en)
const fr = new Translator("fr", grammar_fr)

// 4. Translate
en.translate(messages_en.found, { count: "3", what: "party", place: "Paris" })  // "Found 3 parties in Paris"
fr.translate(messages_fr.found, { count: "3", what: "cheval", place: "Paris" }) // "3 chevaux à Paris"
```

Messages are ordinary strings (`"…"`), not template literals (`` `…` ``): their placeholders are replaced by `translate()`.

### Placeholders

- `${name}` is replaced by the value of `name`.
- `${name:plural}` is replaced by the plural of that value, according to the grammar of the translator.

Each form of a placeholder is replaced once per message: to repeat a value, give it a second name.
If a placeholder remains because its value is missing, `translate()` throws an error (unless the message starts with it).

### Messages by key

`translateKey(messages, key, values)` translates the message found under a key, and throws an error if there is none.

A `Translation` is a `Translator` that holds its messages. Messages can be added to its `dict` at runtime:

```ts
import { Translation, grammar_en } from "@rr0/lang"

const translation = new Translation("en", grammar_en, { dict: { hello: "Hello ${name}" } })
translation.add("bye", "Goodbye ${name}")

translation.translateKey(translation.messages.dict, "bye", { name: "Jo" })  // "Goodbye Jo"
```

### Other languages

A language is a `Grammar`, that is an object with two methods:

```ts
import type { Grammar } from "@rr0/lang"

const grammar_es: Grammar = {
  plural: str => /[aeiou]$/.test(str) ? str + "s" : str + "es",
  at: (str, gender) => gender === "female" ? "en la " : "en el "   // What comes before a place
}
```

The included grammars follow the general rules only (a final `y` becomes `ies` in English, `al` becomes `aux` in French):
they don't know irregular plurals.

## Related packages

- [`@rr0/common`](https://www.npmjs.com/package/@rr0/common): the utilities it relies upon, its only dependency
- [`@rr0/cms`](https://www.npmjs.com/package/@rr0/cms): a website generator that uses it to render pages in several languages

## Development

```shell
npm install
npm test
npm run build
```

## License

[MIT](LICENSE)
