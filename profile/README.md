<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/portabletext/portabletext/master/logo-white.svg">
  <img alt="Portable Text logo" src="https://raw.githubusercontent.com/portabletext/portabletext/master/logo.svg">
</picture>

# Portable Text

Portable Text is a JSON-based specification for block content. It describes text, its formatting and any custom blocks you add, without tying any of it to a presentation.

Start at [portabletext.org](https://www.portabletext.org), or read the [specification](https://github.com/portabletext/portabletext).

## Edit

- [editor](https://github.com/portabletext/editor): the Portable Text Editor, a React editor driven by a schema and customised through Behaviors. Try it in the [playground](https://playground.portabletext.org) or follow [getting started](https://www.portabletext.org/editor/getting-started/).
- The same repo holds the editor's plugins, toolbar and keyboard shortcuts, and the packages it is built on: `@portabletext/schema`, `@portabletext/traversal`, `@portabletext/patches` and `@portabletext/html`.
- [plugin-sdk-value](https://github.com/portabletext/plugin-sdk-value): connects the editor to a Sanity document through the Sanity App SDK.

## Render

- [react-portabletext](https://github.com/portabletext/react-portabletext), [vue-portabletext](https://github.com/portabletext/vue-portabletext), [svelte-portabletext](https://github.com/portabletext/svelte-portabletext), [solid-portabletext](https://github.com/portabletext/solid-portabletext), [astro-portabletext](https://github.com/portabletext/astro-portabletext) and [react-native-portabletext](https://github.com/portabletext/react-native-portabletext)
- [to-html](https://github.com/portabletext/to-html), [react-pdf-portabletext](https://github.com/portabletext/react-pdf-portabletext), [portable-text-to-liquid](https://github.com/portabletext/portable-text-to-liquid) and [dotnet-portable-text](https://github.com/portabletext/dotnet-portable-text)

See [rendering](https://www.portabletext.org/rendering/) for how they fit together.

## Convert

- [markdown](https://github.com/portabletext/markdown): Markdown to Portable Text and back.
- [google-docs](https://github.com/portabletext/google-docs): Google Docs to Portable Text and back.
- `@portabletext/html` in the [editor](https://github.com/portabletext/editor) repo: HTML to Portable Text.
- [block-tools](https://github.com/portabletext/block-tools) and [sanity-bridge](https://github.com/portabletext/sanity-bridge): HTML conversion and schema conversion for Sanity schemas.
- [contentful-rich-text-to-portable-text](https://github.com/portabletext/contentful-rich-text-to-portable-text): Contentful rich text to Portable Text.

## Build on it

- [types](https://github.com/portabletext/types): shared TypeScript types.
- [toolkit](https://github.com/portabletext/toolkit): helpers for working with Portable Text values.
- [thumbjar](https://github.com/portabletext/thumbjar): tests rich text editors against a real Android or iOS keyboard.

Portable Text is developed and maintained by the team at [Sanity](https://www.sanity.io).
