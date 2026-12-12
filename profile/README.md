# 🥇 Jayess

Jayess is a JavaScript-like programming language that compiles to native executables through Rust. It uses lexical scope and is designed to manage memory automatically by scope without a garbage collector.

| Project | Use it to |
| --- | --- |
| [`jayess`](https://github.com/project-jayess/jayess) | Compile a `.jayess` file to a native executable or generate a Cargo project. |
| [`transpilejs`](https://github.com/project-jayess/transpilejs) | Generate a Cargo project from a `.jayess` file. |
| [`jayesstorust`](https://github.com/project-jayess/jayesstorust) | Use the Rust backend programmatically or contribute to the compiler. |

## 🚀 Build your first program

Install Node.js 22 or newer and put `cargo` and `rustc` on your PATH. Save this program as `hello.jayess`.

```javascript
function main() {
  return 0;
}
```

```sh
npx jayess@latest hello.jayess
```

A native program needs a top-level `main` function. The CLI writes the Cargo project under `build` in your working directory and prints the executable's absolute path. Run that executable to try the example, which exits with code `0`.

Use a new or empty output directory when generating a project. Choose another directory with `--out-dir`, or rebuild the existing project with Cargo.

```sh
npx jayess@latest hello.jayess --out-dir hello-build
cargo build --manifest-path build/Cargo.toml
```

## 🦀 Generate a Cargo project

Use `--emit-rust` with `jayess`, or use the standalone `transpilejs` CLI, which requires Node.js 20 or newer. Both commands print the path to the generated `Cargo.toml`. The `--emit-rust` flag works without Cargo when the compiler can resolve the source's dependencies locally.

```sh
npx jayess@latest hello.jayess --emit-rust --out-dir hello-rust
npx transpilejs@latest hello.jayess
cargo build --manifest-path ./rust-out/Cargo.toml
```

By default, `transpilejs` writes to `./rust-out`. You can pass a different directory as the second argument, with `--out-dir`, or with `-o`. Run `npx jayess@latest --help` or `npx transpilejs@latest --help` for CLI options.

## 🛠️ Compiler backend

| API | Result |
| --- | --- |
| `transpile(source, options?)` | Returns Rust source for a self-contained module. |
| `transpileFile(entryFilename, targetDirname, options?)` | Generates a Cargo project and returns its manifest and entry paths. |
| `await compileFile(entryFilename, targetDirname, options?)` | Builds with Cargo and returns the executable or library path along with the project paths. |

In a `jayesstorust` checkout, run `npm test` for automated checks or `npm run dev -- <entry-file> [project-directory]` to rebuild and restart a native program as you edit. [Development mode guide](https://github.com/project-jayess/jayesstorust/blob/main/docs/dev-mode.md)

## 📖 Language and documentation

The compiler supports top-level functions, lexical bindings, conditionals, loops, fixed-shape objects, and closures that share mutable captures. File-based compilation resolves static function imports and exports. [Feature matrix](https://github.com/project-jayess/jayesstorust/blob/main/docs/feature-matrix.md)

- [Jayess programming language brief](https://github.com/project-jayess/jayesstorust/blob/main/docs/jayess-programming-language-brief.md)
- [Jayess language design](https://github.com/project-jayess/jayesstorust/blob/main/Jayess.md)
- [Rust backend documentation](https://github.com/project-jayess/jayesstorust/blob/main/docs/overview.md)
- [Implementation checklist](https://github.com/project-jayess/jayesstorust/blob/main/checklist.md)

## 💪 Project support

Jayess was created by [Victor Chanil Park](https://github.com/opdev1004). [Sponsor the project](https://github.com/sponsors/opdev1004).

## 💯 License

Jayess is released under the [MIT license](https://github.com/project-jayess/jayesstorust/blob/main/LICENSE).
