# 🥇 Jayess

Jayess is a JavaScript-like programming language that compiles to native executables and shared libraries through Rust. It uses lexical scope and is designed to manage memory automatically by scope without a garbage collector.

| Project | Use it to |
| --- | --- |
| [`jscompiler`](https://github.com/project-jayess/jscompiler) | Compile Jayess with the standalone desktop app or command line. |
| [`jayess`](https://github.com/project-jayess/jayess) | Use the Node.js CLI to build native executables and shared libraries or generate a Cargo project. |
| [`transpilejs`](https://github.com/project-jayess/transpilejs) | Generate a Cargo project from a `.jayess` file. |
| [`jayesstorust`](https://github.com/project-jayess/jayesstorust) | Use the Rust backend programmatically or contribute to the compiler. |

## 📦 Download Jayess Compiler

**v0.2.0** · [Release notes and assets](https://github.com/project-jayess/jscompiler/releases/latest)

| Platform | Download |
| --- | --- |
| Windows | [jayess-0.2.0.exe](https://github.com/project-jayess/jscompiler/releases/download/v0.2.0/jayess-0.2.0.exe) |
| Linux x64 | [jayess-0.2.0-linux-x64.tar.gz](https://github.com/project-jayess/jscompiler/releases/download/v0.2.0/jayess-0.2.0-linux-x64.tar.gz) |

Open the Windows executable or extract and run `./jayess-0.2.0` on Linux. Run the compiler without arguments to open the desktop window, or use its `transpile` and `compile` subcommands. Native builds require Cargo on PATH and a linker for the Rust target. For shared libraries, use the Node.js CLI below. [Standalone compiler guide](https://github.com/project-jayess/jscompiler#command-line)

## 🚀 Build your first program

For the Node.js CLI, install Node.js 22 or newer and put `cargo` and `rustc` on your PATH. Save this program as `hello.jayess`.

```javascript
function main() {
  return 0;
}
```

```sh
npx jayess@latest hello.jayess
```

Executable builds need a top-level `main` function. The CLI writes the Cargo project under `build` in your working directory and prints the absolute path to the executable or shared library. Run that executable to try the example, which exits with code `0`.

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

## ⚙️ Project settings

The Node.js CLI reads the `jayess` object in the closest `package.json`, starting from the entry file's directory. These settings apply to native builds and `--emit-rust`.

```json
{
  "name": "hello",
  "version": "1.2.3",
  "jayess": {
    "icon": "assets/hello.png"
  }
}
```

The icon path is relative to the manifest. Windows MSVC builds can embed an executable icon from an ICO, PNG, JPEG, or another supported image format. Native artifact names include the package version by default, such as `jayess_program-1.2.3.exe`. Set `jayess.versionedArtifacts` to `false` to use the unversioned name.

To select a manifest explicitly, pass a path relative to your working directory.

```sh
npx jayess@latest src/hello.jayess --package-json config/package.json
```

Set `jayess.projectKind` to `"shared-library"` to build a shared library. The settings guide covers export signatures, Cargo dependencies, and supported icon formats. [Compiler project settings](https://github.com/project-jayess/jayesstorust/blob/main/docs/project-settings.md)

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
