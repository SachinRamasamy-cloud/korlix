# Korlix

![Korlix compiler architecture](docs/readme/compiler-architecture.svg)

**Korlix** is an indentation-based frontend language and Rust compiler for building websites and browser applications using readable `.klx` files. It brings pages, reusable components, styling, reactive state, events, routing and API operations into one language, then generates standard HTML, CSS and JavaScript.

[Language guide](https://sachinrtech.vercel.app/korlix) · [Documentation index](docs/00-index.md) · [User manual](docs/KORLIX_USER_MANUAL.md) · [V2 showcase](examples/v2-showcase) · [Implementation status](docs/18-implementation-status.md)

## Why I built Korlix

Frontend development often involves many independent libraries: markup, styling, components, state, routing, API clients and build tooling. I wanted to explore how common frontend requirements could be expressed in one language instead of assembling a separate dependency for each concern.

Korlix is not another UI framework on top of React. The compiler emits browser-native assets and includes its own runtime for interactivity. React, Vue, Angular, Bootstrap and Tailwind are not required by generated applications.

## Project overview

| Area | Current implementation |
| --- | --- |
| Language | Indentation-based V2 syntax; V1 syntax retained for migration |
| Compiler | 12 Rust workspace crates |
| Output | HTML, CSS and JavaScript |
| Native HTML/SVG names | 137 |
| Registered components | 115 (35 dedicated schemas, 80 generic entries) |
| Styling | JIT utilities, semantic tokens, 26 color families with levels 0–12 |
| State and logic | State, functions/actions, expressions, conditions and loops |
| Data | GET query state, HTTP mutations, reload and pagination |
| Themes | Light, dark and automatic |
| Build modes | Static multipage foundation; experimental SPA |

Registry counts are documented in the inspected V2 implementation, not a new benchmark. Generic components do not all provide specialized behavior or accessibility guarantees.

## Architecture

```mermaid
flowchart TD
    S[".klx source files"] --> D["File and route discovery"]
    D --> L["Lexer: indentation and tokens"]
    L --> P["Parser and AST"]
    P --> R["Resolver and semantic validation"]
    R --> C["Component and layout lowering"]
    C --> U["Utility scanner and JIT CSS"]
    C --> H["HTML generation"]
    C --> J["JavaScript generation"]
    R --> M["Runtime feature analysis"]
    M --> B["Browser runtime and manifest"]
    U --> O["dist: CSS"]
    H --> Q["dist: route HTML"]
    J --> T["dist: app.js"]
    B --> V["dist: runtime assets"]
    O --> W["Browser"]
    Q --> W
    T --> W
    V --> W
```

### Rust workspace

| Crate | Responsibility |
| --- | --- |
| `korlix-core` | Configuration, source spans and diagnostics |
| `korlix-lexer` | Lexical analysis and indentation |
| `korlix-parser` | Token stream to syntax tree |
| `korlix-ast` | Language structures and expressions |
| `korlix-resolver` | Files, imports and route resolution |
| `korlix-compiler` | Pipeline orchestration and semantic checks |
| `korlix-components` | Component schemas and expansion |
| `korlix-style` | Utility registry and JIT CSS |
| `korlix-runtime-plan` | Runtime feature analysis |
| `korlix-codegen` | HTML, CSS, JavaScript and route output |
| `korlix-dev-server` | Axum server, file watching, WebSocket reload |
| `korlix-cli` | Command-line interface |

[Detailed compiler architecture](docs/11-compiler-architecture.md)

## Quick start

Repository-documented npm installation (Node.js 18+):

```bash
npm create korlix@latest my-app
cd my-app
npm install
npm run dev
```

Or use the CLI:

```bash
npm install --global korlix
korlix --version
korlix new my-site
cd my-site
korlix check
korlix dev
```

Default local address: http://localhost:3000. Use `korlix dev`, not `korlix run`. Registry availability has not been independently checked.

### Build the compiler from source

```bash
git clone https://github.com/SachinRamasamy-cloud/korlix.git
cd korlix
cargo build --release -p korlix-cli
```

See [setup](SETUP.md) and [getting started](docs/01-getting-started.md) for prerequisites.

## Language in practice

### Reactive counter

```klx
page Counter at "/counter"
  state count: int = 0
  h1 "Count: {count}"
  button "Increase" click=increment

  fn increment
    count += 1
```

### Complete source-backed showcase

The following example is taken from the repository's V2 showcase:

```klx
component feature-card
  prop title: string
  prop description: string

  card variant=raised
    h3 title
    p description

page Home at "/"
  state count: int = 0
  state page: int = 1

  section .surface-canvas .content-content
    badge variant=soft "Korlix V2"
    h1 "Build websites with one readable language"
    p "HTML, Korlix-native colors, components, state, pagination and API calls."

    row
      button "Count: {count}" variant=primary click=increment
      button "Reset" variant=ghost click=reset

  grid .tablet:grid-cols-2 .desktop:grid-cols-3
    feature-card title="Modern HTML" description="Use semantic HTML tags directly."
    feature-card title="Theme aware" description="Light, dark and automatic modes are built in."
    feature-card title="100+ components" description="Cards, navigation, forms, overlays and data UI."

  card variant=outline
    h2 "Pagination"
    pagination page=page pages=12 url-sync

  card variant=soft
    h2 "API example"
    p "The query below exposes users.data, users.loading, users.error and users.reload()."
    get users "/api/users"

  fn increment
    count += 1

  fn reset
    count = 0
```

For application layouts, imports, required typed props, default slots, native HTML and SVG, refer to the [V2 language guide](docs/12-korlix-v2-language.md) and [HTML reference](docs/13-html-reference.md). Advanced named-slot invocation, event forwarding and full component-instance isolation remain incomplete.

### Styling and themes

```klx
app MyApp
  theme auto

page Home at "/"
  section .surface-canvas .content-content
    card .surface-raised .outline-outline
      h2 "Theme-aware content"
    theme-toggle
```

Native color prefixes include `surface-`, `content-`, `outline-`, `accent-`, `fill-`, `stroke-`, `ring-color-` and `caret-color-`. Legacy utility aliases are also supported. The compiler emits detected utility styles.

| Prefix | Minimum width |
| --- | --- |
| sm | 576 px |
| md | 768 px |
| lg | 992 px |
| xl | 1200 px |
| 2xl | 1400 px |

[Colors and themes](docs/14-korlix-colors-and-themes.md) · [Utility reference](docs/06-colors-and-utilities.md) · [Component catalogue](docs/15-component-catalog-v2.md)

### API queries and mutations

```klx
page Users at "/users"
  get users "/api/users"

  if users.loading
    spinner
  else
    for user in users.data
      profile-card user=user
```

```klx
fn saveUser
  post "/api/users" { name: name, email: email }
  reload users
```

Queries expose data, loading, error and reload support; mutations include POST, PUT, PATCH and DELETE. The backend is separate from the generated frontend. Advanced authentication, caching, retry, cancellation and typed response contracts remain limited.

[API and pagination reference](docs/16-scripting-api-pagination.md)

## CLI and development workflow

| Command | Responsibility |
| --- | --- |
| `korlix new <name>` | Create project |
| `korlix dev` | Development server and rebuilds |
| `korlix check` | Lexical, parsing, utility and semantic checks |
| `korlix check --ast` | Check and print AST |
| `korlix build --mode static` | Static multipage output |
| `korlix build --mode spa` | Experimental SPA output |
| `korlix preview --port 4173` | Preview compiled output |
| `korlix --version` | Show version |

Hot Drop currently recompiles and broadcasts a full browser reload after successful changes; granular CSS-only/state-preserving updates are not claimed. The CLI accepts dedicated audit flags (`--a11y`, `--security`, `--seo`), but the current check handler does not implement their separate analysis passes.

## Project structure

```text
korlix/
├── crates/                 # 12 Rust workspace crates
├── examples/v2-showcase/    # End-to-end language fixture
├── npm/                    # npm tooling
├── runtime/                # Runtime-related source
├── templates/              # Project templates
├── tests/                  # Lexer, style, component, API and integration tests
├── docs/                   # Language and engineering documentation
├── Cargo.toml
└── README.md
```

## Validation and conformance

The repository documents the following release gates:

```bash
cargo fmt --all -- --check
cargo check --workspace
cargo test --workspace
node --check crates/korlix-compiler/runtime-bundle/korlix.runtime.js
```

Test layers cover tokenization, parsing, component contracts, utility generation, compilation, V2 syntax and runtime behavior. See [testing and conformance](docs/17-testing-and-conformance.md). No fresh compiler test run or browser benchmark is claimed by this documentation update.

## Workflow Inspector — planned

The proposed inspector targets missing error paths, unreachable routes, unbounded retries, uncleared loading states and other workflow defects. Its design uses a deterministic graph derived from compiler semantics, then overlays development-time execution traces.

```mermaid
flowchart LR
    A["Resolved program"] --> B["Workflow lowering"]
    B --> C["Normalized workflow IR"]
    C --> D["Deterministic validation"]
    C --> E["Instrumentation plan"]
    E --> F["Dev runtime traces"]
    D --> G["Inspector UI"]
    F --> G
    D --> H["JSON / SARIF"]
```

**This is a roadmap diagram, not shipped functionality.** Workflow commands and new workflow crates are not in the current CLI/workspace. See [future roadmap](docs/KORLIX_FUTURE_ROADMAP.md) and the [previous detailed design overview](https://github.com/SachinRamasamy-cloud/korlix/blob/47e4486414714e9713db7138262b3d8a296343d1/README.md) for its design, rule catalogue and test plan.

## Current scope and limitations

- Static multipage compilation is the stable foundation; SPA output is experimental.
- Not all registered components are fully specialized or accessibility-certified.
- Full type inference, JS/TS interoperability, package registry, LSP and SSR/SSG remain future work.
- Advanced state isolation, strict CSP support and production-grade API policies are incomplete.

[Implementation status](docs/18-implementation-status.md) · [Full user manual](docs/KORLIX_USER_MANUAL.md) · [Changelog](CHANGELOG.md)

## Author

**Sachin Ramasamy** — Full-Stack Software Engineer

[Portfolio](https://sachinrtech.vercel.app/) · [Korlix guide](https://sachinrtech.vercel.app/korlix) · [GitHub](https://github.com/SachinRamasamy-cloud/korlix)
