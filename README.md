# Genova Language Support for Visual Studio Code

Syntax highlighting and editor language configuration for the **Genova Programming Language** (`.gnv`, `.genova`).

## Features

* **Syntax Highlighting:** Full TextMate grammar (`source.genova`) covering:
  * Control flow keywords (`if`, `else`, `while`, `for`, `return`, `yield`, `switch`, `case`, `default`, `break`, `continue`, `do`)
  * Built-in types (`bool`, `int8`, `int16`, `int`, `long`, `float`, `double`, `char`, `char16`, `char32`, `string`, `void`, `auto`, `object`, `struct`, `enum`) and modifiers (`const`, `static`, `dynamic`, `signed`, `unsigned`)
  * Function declarations and calls, including expression-bodied functions (`=>`)
  * Single-line (`//`) and multi-line (`/* ... */`) comments
  * Integer, floating-point, boolean (`true`, `false`), character, and string literals with escape sequence validation
  * Arithmetic, bitwise, logical, relational, and compound assignment operators
* **Editor Ergonomics:**
  * One-click comment toggling (`Ctrl+/` or `Cmd+/`)
  * Auto-closing and surrounding pairs for `{}`, `()`, `""`, and `''`

## Example

```genova
int add(int x, int y) => x + y;

int main()
{
    int x = 33;
    int y = 45;

    return add(x, y);
}
```

## Installation

### From a `.vsix` Package
1. Open the **Extensions** view in VS Code (`Ctrl+Shift+X` or `Cmd+Shift+X`).
2. Click the **`...`** menu in the top-right corner of the Extensions sidebar.
3. Select **Install from VSIX...** and choose `genova-language-0.0.1.vsix`.

### From Source
1. Clone or copy this extension folder into your local VS Code extensions directory:
   * **Windows:** `%USERPROFILE%\.vscode\extensions\`
   * **Linux / macOS:** `~/.vscode/extensions/`
2. Restart Visual Studio Code.

## Related Links

* **Compiler Repository:** [ngriebel1/genovac](https://github.com)

## License

This extension is licensed under the [GPL-3.0 License](LICENSE.txt).