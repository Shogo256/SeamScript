# Changelog

All `@seamscript/*` packages and `create-seamscript` are released together, with one version number. Releases are on GitHub: https://github.com/Shogo256/SeamScript/releases

## Unreleased

### Fixed

- **esbuild named the wrong line** for an import it could not resolve or for the module importing a file that failed to compile: the imports the compiler adds went on new lines at the top. They now go on the line of the file's first import (or of its first statement), so no line moves.

## 0.1.4

### Fixed

- **`JSON.parse` with a reviver let outside data through unchecked.** The reviver receives every parsed value as `any`. It is now SEAM2001: parse without one and convert values after decoding.
- **A type argument on a library's `any` default let outside data through.** `get<Customer>(url)`, or `const r: Res<Customer> = await get(url)`, where the library declares `get<T = any>`, named the type of unchecked data without a decode. It is now SEAM2005, like using the `any` itself; a type parameter determined by an argument (`post<T = any>(url, body: T)`) is not affected.
- **`signal?: AbortSignal` made a latest function impossible to call** (every call was TS2345 against `never`). An optional or defaulted AbortSignal parameter now works like a required one.
- **A latest function that returns something other than a Result** is SEAM1401, saying what it returns, instead of three TypeScript errors about the generated wrapper.
- **`const { PORT } = process.env`** is SEAM2004 with a hint, instead of TS2339 on `Unknown`.
- **`Date` and other lib types in a boundary** are SEAM1101 saying what to declare instead (`Zoned` for `Date`), instead of TS2740. A union decode target's message is about decode targets.
- **Settings errors in tsconfig.json** are `error SEAM0001` (they printed as `error TS0`).
- **`Pcm<Int16, ...>` read a `Float32Array` as bytes.** A typed array of another sample type now fails with `rule: "format"`, as `Pcm.of` already refused it.
- **While the WASM core loads (`core: "deferred"`), `Text.nfc`, `Text.nfd` and decoding a Text field threw for ASCII.** ASCII is returned as is, as the READMEs say.
- **A SEAM2001 message could quote compiler output** as where the data came from: ``(from `JSON.parse(__unknown(e.data))`)``. It quotes the source as written: ``(from `JSON.parse(e.data)`)``.
- The generic SEAM1101 message lists `Bytes`, `Pcm` and `Planar`; `Pcm.of` says "an Int16Array".

### Changed

- The VS Code extension (`seamscript-0.1.4.vsix`) and the `seamscript-core` crate carry the release's version.

## 0.1.3

### Added

- **`Decoder<T>` needs no import**, like `SeamResponse`. A boundary is a value of this type, and `decode b from json text` already took one in place of a type name, so a single `get<T>(b: Decoder<T>, url)` can fetch and check any boundary; but the type had to be imported from `@seamscript/runtime`, and the README never showed it. Found by an app that wrote the same fetch-and-decode function once per boundary.
- **`Unknown.of(value)`** marks a value as outside data, for tests: `decode Order from Unknown.of({ ... })` is checked exactly like a response body. Before, tests needed `as unknown as Unknown`. It is an identity function at run time and is allowed everywhere, as marking a value Unknown only takes uses away.

### Changed

- **SEAM2001 says which value holds the Unknown data and where it came from.** ``Unknown data in `text` (from `res.text()`, line 12) cannot flow into string here``; for a value that holds Unknown inside it, the place: ``Unknown data in `res.json()` (`res` is SeamResponse) cannot flow into ...``. The origin follows `const` declarations in the same file. Before, the message only said "Unknown data", which was confusing when the value was a `SeamResponse`, not Unknown itself.

### Fixed

- **The hint to type a variable `SeamResponse` was missing for `Response | undefined`**, the usual type of a variable declared before a `try`. It now shows whenever the destination's type includes the lib's `Response`, and says what to write instead of telling the reader to decode.

## 0.1.2

### Added

- **Deadlines for `latest` calls: `f.within(ms)(...args)`.** A call that has not settled `ms` milliseconds after it started aborts its `AbortSignal` and resolves to `Timeout` (`{ ok: false, error: { kind: "timeout", ms } }`), or to `Stale` if a newer call started meanwhile. It shares the line with plain calls, on a function and on a fork. Before, a deadline meant a `setTimeout` race written by hand, which neither aborted the request nor kept the latest-wins guarantee. Found by an app whose server calls an AI with a 2-second budget (CS Pro's chat widget).
- **SEAM1403: a `fetch` in a latest function that does not take the function's signal.** Such a request keeps running after the call is superseded, cancelled or out of time, so the server keeps working (and paying) for an answer nobody reads. The quick fix passes `signal`. An init object that is not a literal, or that spreads another object, is left alone.
- **`poll(read, { every, maxEvery?, onResult })`** in `@seamscript/runtime`: reads one at a time, `every` ms apart after each read ends, doubles the wait after failures up to `maxEvery`, starts no read while the page is hidden (and reads at once when it is shown if one fell due), and stops for good on `stop()`, aborting a read in flight. For state a page must notice changing on the server, such as a switch that turns a feature off.


### Fixed

- **A variable typed `Response` for `fetch`'s result was rejected without saying what to write.** `let res: Response; res = await fetch(...)` (the usual shape when the fetch sits in a `try`) is SEAM2001, rightly, as the lib's `Response` lets `json()` escape as `any`; but the type to use, `SeamResponse`, had to be imported by hand. It is now available without an import, like `fetch` itself, and SEAM2001 into `Response` says to type the variable `SeamResponse`. Found by the first app built outside this repository (a messenger screen).

### Tests

- A boundary whose branded fields are all string-based (`Zoned`, `Text`, `Decimal`) keeps their types through `decode`, for one value and for an array. `Encoded<NoInfer<T>>` fixed this; the test guards it, since an `Int64` field hides the bug.

## 0.1.1

### Fixed

- **Spreading Unknown into an object literal or JSX props let its fields out unchecked.** `{ ...JSON.parse(s) }` gave a copy whose type had only the Unknown brand's symbol key, which TypeScript accepts as `Record<string, string>` and the like, so the data reached typed code without a `decode`. It is now SEAM2001, for every source of outside data. An array spread is still allowed where the destination keeps Unknown (`Unknown[]`).
- **Node.js 22.18 or later** (24.11 or later on the 24 line) is required, as Babel 8, which the compiler's parser is a fork of, requires. 0.1.0 said Node 20; on it, `npm install` half-worked and the dev server failed with an error about native bindings. `create-seamscript` now says so and stops before creating anything, and new apps declare the range in `engines`.
- **The Vite dev server pre-bundles dependencies again.** Its dependency scan read `.seam.ts` files without compiling them, stopped at the first `boundary`, and skipped pre-bundling (`Failed to run dependency scan`).

### Added

- **`@seamscript/runtime/node`**: `env.get` / `env.all` and `file.readText` / `file.readJson` return the environment and files as an Unknown that hides its contents at run time as well. Every use but `decode` throws `UnknownAccess`, naming the operation and never the value, and `console.log` prints `[Unknown]`.
- **Node.js sources of outside data in `seamc check`**: `process.env.X` (each variable read; `process.env` used whole is Unknown whole), `fs.readFileSync`, `fs/promises` `readFile` and the data passed to `fs.readFile`'s callback, matched in `@types/node`'s own declarations. Testing or listing the whole of `process.env` (`"PORT" in process.env`, `Object.keys(process.env)`) is SEAM2001, with a message showing how to decode one variable instead.

## 0.1.0

The first release: the `boundary`, `decode`, `latest` and `Unknown` constructs and the boundary types (`Text`, `Int64`, `Decimal`, `Zoned`, `Bytes`, `Pcm`, `Planar`), the compiler (`seamc`, Vite and unplugin plugins), the WASM core, the editor plugin, `@seamscript/react` and `create-seamscript`. Projects are checked by edition 2026.
