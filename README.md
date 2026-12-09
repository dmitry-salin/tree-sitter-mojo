# tree-sitter-mojo

[![CI][ci]](https://github.com/dmitry-salin/tree-sitter-mojo/actions/workflows/ci.yml)

[Mojo](https://mojolang.org/) grammar for [Tree-sitter](https://tree-sitter.github.io/tree-sitter/)

## Features

* Supports nightly syntax - [Mojo Language Reference](https://mojolang.org/nightly/docs/reference/)
* Grammar rules are structured to minimize the parser's state count
* The distinction between named and anonymous nodes is critical for navigating code based on an abstract syntax tree and editing it structurally (for example, the [“syntactic selection and modification”](https://ki-editor.org/docs/introduction#1-first-class-syntactic-selection) feature in `Ki` editor, which works out of the box without any additional configuration). Rules in this grammar are tailored to make structural navigation and editing more convenient
* Includes self-contained queries in `nvim` format at [`nvim-queries/mojo/highlights.scm`](https://github.com/dmitry-salin/tree-sitter-mojo/blob/main/nvim-queries/mojo/highlights.scm)

## References

* [Mojo Reference](https://mojolang.org/nightly/docs/reference/)
* [Python 3 Reference](https://docs.python.org/3/reference/index.html)

## License

[MIT](LICENSE)

[ci]: https://img.shields.io/github/actions/workflow/status/dmitry-salin/tree-sitter-mojo/ci.yml?logo=github&label=CI
