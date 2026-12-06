# Platinum Language Support for VS Code

This folder contains a declarative VS Code extension for `.pl` files.
It provides TextMate syntax highlighting, Platinum comments and bracket
behavior, and snippets. It does not yet provide diagnostics, completion, or
other language-server features.

## Try it locally

1. Open this folder in VS Code.
2. Press `F5` to launch the Extension Development Host.
3. Open or create any `.pl` file in the Extension Development Host.
4. Type a prefix such as `plmain`, `plfunc`, `plclass`, or `plifelse` and accept
   the Platinum snippet.

No npm install or build step is needed; the extension has no runtime code or
external dependencies. The included `.vscode/launch.json` configures the
Extension Development Host launch.

## Included editor support

- `.pl` file association and the `platinum` language ID.
- Highlighting for comments, strings, characters, loop labels, attributes,
  macros, numeric literals, declarations, keywords, primitive types, and
  operators.
- `#` line comments and `#* ... *#` block comments.
- Automatic pairing for braces, brackets, parentheses, and double quotes.
  Single quotes are intentionally not auto-closed because they begin both
  character literals and loop labels such as `'outer`.
- Snippets for common declarations, control flow, macros, and variables.

For packaging and future LSP integration, see
[the editor-extension guide](https://github.com/platinum-language/platinum-llvm-py/blob/main/docs/editor-extension.md).

This extension is licensed under the MIT License. See [LICENSE](./LICENSE).
