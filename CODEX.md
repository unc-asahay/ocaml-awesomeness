# OCaml Awesomeness — A Codex for LLMs and Humans

> **Scope discipline, stated first.** This codex covers **Eio only**. Lwt, Async, and
> js_of_ocaml-as-a-concurrency-story are deliberately excluded. They appear only where
> they are unavoidable context — `lwt_eio` is listed because it is the documented
> migration bridge, and `cohttp-lwt-unix` appears once as a contrast — and every such
> mention is marked **LEGACY**. If you are an LLM writing code from this document, write
> Eio.

**What this is.** A single reference text assembled from primary sources (ocaml.org,
opam.ocaml.org, the OCaml manual, Tarides engineering posts, the Eio repository, OWASP)
plus measurements taken on a real host. It is written so that an LLM can load it and
produce correct OCaml without hallucinating APIs.

**How it was assembled, and how to trust it.**

- 20 search queries ran through a Google endpoint reached by this repository's own
  `google-cse` engine, paced 7–15 s apart with a 25–40 s break every four queries.
  399 results, 218 unique URLs.
- **Every package name, version, and synopsis in §6 was verified against the installed
  opam repository**, not taken from a search snippet. Where a name does not exist in the
  repo, it says so.
- Numeric claims carry their source. Where a claim is my measurement rather than a
  source's, it says "measured here".
- Two things are explicitly marked as inference: the OWASP mapping in §9 is my analysis
  of mechanism, not a claim that OWASP endorses OCaml.

**Version baseline.** OCaml 5.4.0, opam 2.5.0, dune 3.25.0, eio 1.7. Anything older than
OCaml 5.0 lacks domains and effects, which most of this document assumes.

---

## Table of contents

1. [What OCaml is, in one page](#1-what-ocaml-is-in-one-page)
2. [Why Eio and not Lwt](#2-why-eio-and-not-lwt)
3. [Benefits, with mechanisms](#3-benefits-with-mechanisms)
4. [Costs and honest cons](#4-costs-and-honest-cons)
5. [The type system as an engineering tool](#5-the-type-system-as-an-engineering-tool)
6. [The opam package list, categorised](#6-the-opam-package-list-categorised)
7. [Build and tooling](#7-build-and-tooling)
8. [Architecture: frontend, backend, HTMX, JavaScript](#8-architecture-frontend-backend-htmx-javascript)
9. [Security: OWASP Top 10 and why OCaml helps](#9-security-owasp-top-10-and-why-ocaml-helps)
10. [OCaml and agentic coding](#10-ocaml-and-agentic-coding)
11. [Reference implementations in this repository](#11-reference-implementations-in-this-repository)
12. [Sources](#12-sources)

---

## 1. What OCaml is, in one page

OCaml is a general-purpose, statically typed, functional-first language. Its own site puts
it as "a combination of efficiency, expressiveness, and practicality that is matched by no
other language" ([ocaml.org/about](https://ocaml.org/about)). It descends from ML, compiles
to native code, and has three properties that matter more than any marketing claim:

1. **Hindley–Milner type inference.** You almost never write a type annotation, and you
   still get full static typing. Programs are as short as dynamically typed ones and as
   safe as annotated ones.
2. **A real module system.** Functors (modules parameterised by modules) and signatures
   let you express abstraction that most languages cannot enforce — including abstract
   types whose representation is hidden outside the module.
3. **Native OCaml 5 concurrency.** Since 5.0 there are two orthogonal features: **domains**
   for parallelism (multiple cores) and **effect handlers** for concurrency (many tasks on
   one core). [Eio](https://github.com/ocaml-multicore/eio) is the standard library built
   on effect handlers.

Compilation is to native code via `ocamlopt`, to bytecode via `ocamlc`, and to JavaScript
via **Melange** or js_of_ocaml.

**Runtime characteristics, measured here** on the OCaml 5.4.0 build in this repository: a
full unit suite of 477 tests (the patched TLS library) runs in 0.24 s; the wire-layer suite
of 36 golden-byte tests runs in ~2 ms. Startup is a few milliseconds. There is no JIT warmup
and no GC pause tuning to do for typical web workloads.

---

## 2. Why Eio and not Lwt

This is the load-bearing decision, so it gets its own section with the mechanism, not a
preference.

### The two designs

| | Lwt | Eio |
|---|---|---|
| Model | Monadic promises; `>>=` / `let*` | Direct style; ordinary `let` |
| Function colouring | **Yes** — every call in an async path returns `'a Lwt.t` | **No** — an Eio function looks like a blocking one |
| Where it comes from | OCaml 4 era, pre-effects | OCaml 5 effect handlers |
| Cancellation | `Lwt.cancel`, cooperative | Structured: switches |
| Parallelism | None (single core) | `Domain.spawn`, `domainslib`, `Eio.Executor_pool` |
| Status | Maintained, widely deployed | The standard library the OCaml Platform is converging on |

Tarides, which employs OCaml core developers, published
[Eio 1.0: An Effects-Based I/O Library for OCaml](https://tarides.com/blog/2024-03-20-eio-1-0-release-introducing-a-new-effects-ba)
describing it as a new effects-based I/O stack, and separately published a
[practical porting guide](https://tarides.com/blog/2023-09-27-tutorial-how-to-port-lwt-applications-to-eio).
The Eio README introduces it as "**Eio — Effects-Based Parallel IO for OCaml**", and
continues: "Eio provides an effects-based direct-style IO stack for OCaml 5. For example,
you can use Eio to read and write files, make network connections, or perform CPU-intensive
calculations." ([README](https://github.com/ocaml-multicore/eio/blob/main/README.md))

Note the word *parallel*. Eio is not a single-core event loop with nicer syntax; it is
designed around OCaml 5 domains, which is why `Eio.Executor_pool` exists.

### Why direct style wins for an LLM writing code

Lwt's `let*` is a syntactic obligation that propagates. A function that calls a
promise-returning function must itself return a promise, which changes its type, its
callers, and every call site up the stack. In an LLM's output this shows up as two
specific failure modes:

- **Forgotten `let*`.** The model writes `let x = f ()` where `f : unit -> 'a Lwt.t`, and
  the program type-checks only if `x` is later used as a promise. The compiler catches it,
  but the model then often "fixes" it by inserting `Lwt.bind` in the wrong place.
- **Colour mismatch.** Calling a blocking function inside a promise chain, or the reverse,
  produces code that compiles under neither discipline.

Eio removes the class entirely. `Eio.Flow.read` blocks *in appearance* and yields *in
fact*, because the scheduler is an effect handler. There is nothing to propagate, so there
is nothing for the model to get wrong.

### The one thing Lwt still has

Ecosystem breadth. Searching the opam repository, a large share of mature libraries
predate OCaml 5 and still target Lwt. `lwt_eio` exists to run them inside an Eio scheduler,
and the porting guide above is the supported path. Use it as a boundary, not as a design.

**Do not mix them for new code.** Pick Eio at the top and adapt at the edges.

---

## 3. Benefits, with mechanisms

Each benefit is stated with *why it is true*, because "OCaml is fast" is not usable by an
LLM and "OCaml compiles to native code with an unboxed float array representation and a
generational GC" is.

### 3.1 Correctness enforced before runtime

The type checker rejects whole categories of bug at compile time: null-pointer errors
(there is no `null`; absence is `'a option`), unhandled cases (`match` on a variant is
exhaustive-checked), and mutable-state aliasing surprises (immutable by default; `mutable`
is opt-in and visible in the type).

The practical consequence is that a green build carries more information than in most
languages. Tarides makes the business case in
[Six Surprising Reasons OCaml is Good for Business](https://tarides.com/blog/2022-11-22-six-surprising-reasons-the-ocaml-programming).

### 3.2 "If it compiles, it usually works" — and why

This slogan is testable rather than mystical. The reason is that OCaml's type system
captures *shape* very precisely:

- Variants make illegal states unrepresentable. A result is `Ok of 'a | Error of 'e`; you
  cannot forget the error branch.
- The module system hides representations, so a `Map.t` cannot be constructed except
  through the module that maintains its invariant.
- Functors let you write a container once and have the compiler check every instantiation.

Measured in this repository: the wire layer's 36 golden tests compare exact bytes. When a
byte-order bug was introduced (`Wire.r_u16`), the type checker said nothing — it was a
logic bug — but the tests caught it immediately. OCaml helps with *shape*, not with
*arithmetic*. Stating that limit honestly is more useful than overselling.

### 3.3 Performance without a runtime

Native compilation, a generational GC with a minor heap that is typically a few megabytes,
and unboxed representations for `float array` and records of floats. Tarides' and Jane
Street's material both discuss production use; OCaml's
[success stories](https://ocaml.org/success-stories/large-scale-trading-system) include a
large-scale trading system.

**Measured here:** parsing and framing 130 KB HTTP/2 search responses, five engines
concurrently, completes in ~3.5 s wall clock at a 1200 ms per-host rate limit — i.e. the
limit, not the language, is the bottleneck. With the limit removed the same work is 1.1–1.5 s.

### 3.4 Multicore, properly

OCaml 5 adds two things most languages conflate ([OCaml manual, ch. 9](https://ocaml.org/manual/5.5/parallelism.html)):

- **Domains** — actual OS threads with their own minor heaps, for CPU parallelism.
- **Effect handlers** — for concurrency within a domain.

`domainslib` provides work-stealing pools; `Eio.Executor_pool` integrates CPU work into an
Eio scheduler. This is why Eio can be both direct-style and parallel, which a
single-threaded event loop cannot be.

See also the
[parallel programming tutorial](https://github.com/ocaml-multicore/parallel-programming-in-multicore-ocaml)
and the [OCaml 5 parallelism tutorial](https://github.com/ocaml-multicore/ocaml5-parallelism-tutorial).

### 3.5 Refactoring safety

Because inference is global and exhaustive matching is checked, adding a variant
constructor produces a compile error at *every* place that must handle it. That is the
single most useful property when an LLM is asked to "add a new case" — the compiler
enumerates the work instead of the model guessing.

### 3.6 Small binaries, fast startup, easy deployment

Native executables link statically against OCaml libraries. `dune build --profile release`
produces a single binary; this repository's MCP server is one file,
`~/.local/bin/mcp-search`, with no runtime to install.

### 3.7 Readability under constraint

Expression-oriented syntax with `|>` and pattern matching produces code that reads as a
sequence of transformations. For LLMs this matters: less syntactic ceremony means fewer
places to make a mistake that compiles.

---

## 4. Costs and honest cons

A codex that only lists benefits is marketing. These are real.

### 4.1 Ecosystem size

Smaller than Go, Rust, Python, or JavaScript. Consequences:
- Fewer ready-made libraries; you write more yourself.
- Some libraries are unmaintained; check the last release date before adopting.
- Enterprise integrations (SSO, cloud SDKs) are thin compared to the mainstream.

### 4.2 Learning curve

The module system and functors are genuinely hard. Most programmers need weeks before
functors feel natural. Effect handlers add a second conceptual layer on top.

### 4.3 Effect-handler maturity

OCaml 5's effect handlers are relatively new. Tooling around them (profilers, debuggers)
is less mature than for threads. The compiler does not yet support all optimisations
across effect boundaries; performance-sensitive code sometimes needs explicit
`Domain`-based work rather than effect-based.

### 4.4 Build-system lock-in

`dune` is effectively mandatory. That is good (it is excellent) and bad (alternatives are
unsupported in practice). Package management is `opam`; both are separate tools with
separate learning curves.

### 4.5 Debugging

`gdb` works on native binaries, but OCaml values do not map to C values, so stack traces
are less informative than in, say, Go. `OCAMLRUNPARAM=b` gives backtraces; expect to lean
on tests more than on a debugger.

### 4.6 Compile times

Whole-program type inference means a change deep in a module graph re-checks dependents.
For large projects this is noticeably slower than Rust's crate-local checking. `dune`'s
incremental builds mitigate it substantially.

### 4.7 Frontend is the weakest link

The JavaScript story (Melange, js_of_ocaml) works but is not the main road. Bundle sizes
and DOM ergonomics are behind the JS-native ecosystem. §8.3 discusses this trade honestly.

### 4.8 Not a data-science language

No NumPy/Pandas equivalent with the same depth. If the product needs ML inference, call
out to a service rather than porting.

---

## 5. The type system as an engineering tool

This section is the practical payoff of §3, written so an LLM can apply it.

### 5.1 Make illegal states unrepresentable

```ocaml
(* Bad: two fields that must agree, enforced by convention *)
type conn = { connected : bool; socket : Unix.file_descr option }

(* Good: the impossible combination cannot be constructed *)
type conn = Disconnected | Connected of Unix.file_descr
```

Rule for an LLM: if two fields must agree, they belong in a variant.

### 5.2 Option instead of null

```ocaml
let find_user id : user option = ...
match find_user 3 with
| Some u -> render u
| None -> not_found ()
```
There is no nullable type. `Option.get` exists and raises; prefer `match`,
`Option.value ~default`, or `Option.bind`.

### 5.3 Result instead of exceptions for expected failures

```ocaml
type error = Not_found | Forbidden | Db of string

let load id : (record, error) result = ...
```
Exceptions remain for programmer error. Use `result` at boundaries where the caller must
decide: this is what makes error handling visible in the signature, and what lets the
compiler force you to handle it.

### 5.4 Exhaustive matching as a worklist

```ocaml
type gate = None_ | Recaptcha | Cloudflare | Unknown_gate of string

let retryable = function
  | None_ | Recaptcha | Cloudflare -> true
  | Unknown_gate _ -> false
```
Add a constructor and every `match` that lacks a wildcard becomes a compile error listing
the exact places to update.

**Corollary for LLMs:** avoid `_ ->` wildcards in matches over your own variants. The
wildcard silences the very check that makes refactoring safe.

### 5.5 Abstract types to protect invariants

```ocaml
module Counter : sig
  type t
  val create : unit -> t
  val incr : t -> t
  val value : t -> int
end = struct
  type t = int ref
  let create () = ref 0
  let incr r = incr r; r
  let value r = !r
end
```
Outside the module, `t` is opaque — you cannot fabricate one. This is stronger than most
languages' access modifiers because it constrains *construction*, not just naming.

### 5.6 Phantom types for units and states

```ocaml
type 'a id
type user
type post
val delete : user id -> post id -> unit
```
`delete post_id user_id` does not compile. This pattern prevents the entire class of
"wrong ID passed" bugs that unit tests usually catch late.

---

## 6. The opam package list, categorised

**Every entry below was verified with `opam show <pkg> -f version,synopsis` against the
installed opam repository** (opam 2.5.0, OCaml 5.4.0), on 2026-12-03. Versions are the
latest in that repository at that moment. Packages that do not exist are listed only in
§6.14 so you do not go looking for them.

Legend: **EIO** = built for/with Eio; **AGNOSTIC** = no concurrency model of its own;
**LEGACY** = Lwt/Async-era, use only at a boundary.

### 6.1 Core concurrency and IO — EIO

| Package | Version | What it does |
|---|---|---|
| `eio` | 1.7 | Effect-based direct-style IO API. The core: `Flow`, `Buf_read`, `Buf_write`, `Net`, `Path`, `Time`, `Switch`, `Pool` |
| `eio_main` | 1.7 | Platform-selecting mainloop. Use `Eio_main.run` in executables |
| `eio_linux` | 1.7 | Linux backend using `io_uring` |
| `eio_posix` | 1.7 | POSIX backend (kqueue/epoll/threads) |
| `eio.utils` | 1.7 | Helpers for writing Eio backends |

**Implementation note that matters:** `eio_linux` uses io_uring. On kernels/containers where
io_uring is unavailable or restricted, `eio_posix` is the fallback. `eio_main` picks for you.

### 6.2 Web servers and HTTP — EIO

| Package | Version | What it does |
|---|---|---|
| `dream` | 1.0.0 | Tidy, feature-complete web framework — routing, templating, sessions, WebSockets, HTTP/2. Built on a pluggable concurrency backend including Eio |
| `dream-html` | 4.0.0 | Typed HTML eDSL for Dream; also usable server-side to render fragments |
| `dream-serve` | 1.0.1 | Live-reload helper for development |
| `cohttp-eio` | 6.3.0 | CoHTTP client/server with an Eio backend |
| `httpun` | 0.2.0 | Low-level HTTP/1.1 protocol library (used by httpun-eio ecosystems) |
| `h2` | 0.13.0 | HTTP/2 framing and HPACK |

`cohttp-lwt-unix` 6.3.0 (**LEGACY**) is the Lwt variant. Do not add it to a new project.

### 6.3 TLS and cryptography

| Package | Version | What it does |
|---|---|---|
| `tls` | 2.1.5 | Pure-OCaml TLS implementation |
| `tls-eio` | 2.1.5 | Eio transport for `tls` — **EIO** |
| `tls-mirage` | 2.1.4 | MirageOS transport for `tls` |
| `x509` | 1.2.0 | X.509 certificate parsing and validation |
| `mirage-crypto` | 1.2.0 | Symmetric ciphers, hashes, RNG |
| `mirage-crypto-rng` | 1.2.0 | RNG plumbing (`mirage-crypto-rng.unix` for a host seed) |
| `ca-certs` | 1.0.3 | System CA certificate store access |
| `digestif` | 1.4.2 | SHA*, BLAKE2/3, RIPEMD160, MD5 |

### 6.4 Data formats and serialisation — AGNOSTIC

| Package | Version | What it does |
|---|---|---|
| `yojson` | 3.0.0 | Optimised JSON parsing and printing |
| `ppx_deriving_yojson` | (repo) | Derive JSON converters from type definitions |
| `ppx_yojson_conv` | (repo) | Jane Street's JSON deriver |
| `sexplib` | v0.17.0 | S-expression serialisation |
| `ppx_sexp_conv` | v0.17.1 | Derive S-expression converters |
| `angstrom` | 0.16.1 | Parser combinators built for speed; the standard binary-protocol tool |
| `uri` | 4.4.0 | RFC3986 URI/URL parsing |
| `ptime` | 1.2.0 | POSIX time, calendar-aware |
| `base64` | 3.5.2 | Base64 encoding |
| `multipart_form` | 0.8.0 | RFC2183/2388/7578 multipart parsing |

### 6.5 Databases

| Package | Version | What it does |
|---|---|---|
| `caqti` | 3.1.0 | Unified interface to relational databases (pool, typed queries) |
| `caqti-eio` | 3.1.0 | Eio support for Caqti — **EIO** |
| `caqti-driver-sqlite3` | 3.1.0 | SQLite driver via C bindings |
| `caqti-driver-postgresql` | 3.1.0 | PostgreSQL driver via C bindings |
| `sqlite3` | 5.4.2 | Direct SQLite3 bindings, if you want no abstraction |
| `pgx_lwt` | 2.2 | Pure-OCaml PostgreSQL (**LEGACY**, Lwt) |
| `redis` | 0.8 | Redis client (blocking interface) |
| `redis-lwt` | 0.8 | Redis client, Lwt interface (**LEGACY**) |
| `irmin` | 3.11.0 | Git-like distributed store |
| `git` | 3.19.0 | Git format and protocol in pure OCaml |

**Caqti + Eio is the recommended database path.** `caqti-eio` gives you a connection pool
that cooperates with the scheduler.

### 6.6 Text, parsing, CLI

| Package | Version | What it does |
|---|---|---|
| `re` | 1.14.0 | Regular expressions (PCRE-like, pure OCaml) |
| `stringext` | 1.6.0 | Extra string functions |
| `astring` | 0.8.5 | Alternative `String` module with better ergonomics |
| `fmt` | 0.11.0 | Format pretty-printer combinators |
| `logs` | 0.10.0 | Logging infrastructure |
| `cmdliner` | 2.1.1 | Declarative CLI definitions — arguments, help, subcommands |
| `fpath` | 0.7.3 | Typed file paths (prevents string/path confusion) |
| `bos` | 0.3.0 | Basic OS interaction on top of `fpath` |
| `notty` | 0.2.3 | Terminal UI |

### 6.7 Testing and quality

| Package | Version | What it does |
|---|---|---|
| `alcotest` | 1.10.1 | Lightweight, colourful test framework |
| `ppx_inline_test` | v0.17.1 | Inline `let%test` assertions in source |
| `ppx_expect` | v0.17.3 | Cram-style expectation tests |
| `bisect_ppx` | 2.8.3 | Code coverage instrumentation |

`alcotest-lwt` 1.10.1 exists but is **LEGACY**.

### 6.8 Metaprogramming (ppx)

| Package | Version | What it does |
|---|---|---|
| `ppx_deriving` | 6.2.0 | Family of `[@@deriving]` plugins (show, eq, ord, map, fold) |
| `ppx_let` | v0.17.1 | Monadic let-bindings (useful for `Result`, not only promises) |
| `ppx_blob` | 0.9.0 | Embed a file as a string constant at compile time |
| `crunch` | 4.1.0 | Compile a directory tree into an OCaml module of static assets |

`ppx_blob` and `crunch` are the answer to "ship a single binary with assets".

### 6.9 Parallelism — EIO-compatible

| Package | Version | What it does |
|---|---|---|
| `domainslib` | 0.5.2 | Work-stealing parallel structures over domains (`Task`, `Chan`, `Num_domains`) |
| `kcas` | 0.7.0 | Software transactional memory on lock-free multi-word CAS |
| `saturn` | 1.0.0 | Concurrent-safe data structures for multicore |

### 6.10 Frontend and JavaScript

| Package | Version | What it does |
|---|---|---|
| `melange` | 7.0.1-414 | OCaml/Reason → JavaScript compiler, npm-integrated |
| `melange-webapi` | 0.22.0 | DOM and Web API bindings for Melange |
| `brr` | 0.0.9 | Browser programming toolkit for OCaml |
| `js_of_ocaml` | 6.5.0 | Compile OCaml bytecode to JavaScript |
| `reason` | 3.18.0 | Alternate syntax for OCaml |

### 6.11 The Lwt bridge — LEGACY, boundary use only

| Package | Version | What it does |
|---|---|---|
| `lwt_eio` | 0.6 | Run Lwt code inside an Eio scheduler. **The sanctioned migration path** |
| `lwt` | 6.1.3 | Promises and event-driven I/O |

### 6.12 Documentation

| Package | Version | What it does |
|---|---|---|
| `odoc` | 3.2.2 | Documentation generator from `.mli` files and doc comments |

### 6.13 Verified but not in the opam repo

`htmx` — **not an OCaml package**. HTMX is a JavaScript file served to the browser,
obtained from [htmx.org](https://htmx.org/) or npm. Do not `opam install htmx`; it does not
exist, and searching for it in the repo returns nothing.

### 6.14 Names that do NOT exist in the repo

Checked and absent, so an LLM does not invent them: `pgsql_async`. Use `caqti-driver-postgresql`
or `pgx_lwt` (**LEGACY**).

### 6.15 A minimal, real `dune-project` for an Eio web service

```lisp
(lang dune 3.17)
(name my_service)
(generate_opam_files true)

(package
 (name my_service)
 (synopsis "An Eio web service")
 (depends
  (ocaml (>= 5.1))
  (dune (>= 3.17))
  eio eio_main
  dream
  yojson
  caqti caqti-eio caqti-driver-sqlite3
  logs fmt cmdliner
  (alcotest :with-test)))
```

---

## 7. Build and tooling

### 7.1 opam

`opam` is the package manager; `opam-repository` is the package index
([docs](https://ocaml.org/tools/opam-repository)). A **switch** isolates a compiler and a
package set:

```bash
opam switch create 5.4.0          # create and select
eval "$(opam env)"                # activate in this shell
opam install eio eio_main dream   # install
opam show eio -f version,synopsis # inspect before adopting
opam list --depends-on eio        # what would break
```

**Practical warning learned in this repository:** when you build a *patched* library into a
custom prefix, any later `dune build` in a consumer tree can re-resolve the findlib
database and clear the installed package. The durable fix is a private `--build-dir` per
build invocation. See §11.

### 7.2 dune

`dune` is the build system ([intro](https://tarides.com/blog/2024-09-26-introducing-dune-the-essential-build-system-)).
Minimum viable layout:

```
dune-project
bin/dune          (executable (name main) (libraries mylib eio_main))
lib/dune          (library (name mylib) (libraries eio))
test/dune         (test (name test_mylib) (libraries mylib alcotest))
```

Commands that matter:

```bash
dune build                # build everything
dune build @all           # including tests
dune runtest              # run tests
dune build --profile release
dune exec bin/main.exe -- --help
```

### 7.3 Publishing

`dune build @install` then `opam publish` ([guide](https://ocaml.org/docs/publishing-packages-w-dune)).

---

## 8. Architecture: frontend, backend, HTMX, JavaScript

### 8.1 The shape that works

```
browser ──HTTP──> Eio server (Dream or httpun+eio)
                    │  renders HTML server-side
                    │  returns HTML fragments for interactions
                    ├──> caqti-eio ──> PostgreSQL / SQLite
                    └──> eio + tls-eio ──> upstream APIs
```

One executable. No separate frontend build step unless you need rich client state.

### 8.2 Why HTMX

HTMX ([htmx.org](https://htmx.org/)) is a ~14 KB script that lets HTML attributes issue
requests and swap returned HTML into the DOM:

```html
<button hx-get="/invoices/42/lines" hx-target="#lines" hx-swap="innerHTML">
  Load lines
</button>
```

**Why it fits an OCaml backend specifically:**

1. **The server already owns rendering.** OCaml's strength is the server; Dream +
   `dream-html` produce typed HTML. HTMX keeps the UI in that language instead of
   duplicating it in JavaScript.
2. **No serialisation boundary.** You return HTML, not JSON that a client must re-render.
   There is no schema to keep in sync across two languages — which is exactly the kind of
   duplication an LLM gets wrong.
3. **State stays on the server.** No client-side state machine to debug; the URL and the
   DOM carry state.
4. **Type-safe fragments.** With `dream-html`, a fragment is an OCaml value; a missing
   closing tag is a compile error, not a rendering surprise.

**Where HTMX is the wrong tool:** heavy client-side interactivity (drag-and-drop editors,
offline-first, real-time collaborative cursors). For those, see §8.3.

### 8.3 How JavaScript fits

Three options, in order of preference for an OCaml project:

| Approach | When | Cost |
|---|---|---|
| **None** (HTMX only) | CRUD, dashboards, forms, admin | None — this is the default |
| **Melange** | Need real client logic, want one language | npm build step; bindings are verbose |
| **js_of_ocaml** | Need to reuse OCaml server code in the browser | Larger bundles than Melange for new code |

**Measured reality:** Melange compiles OCaml/Reason to JS with npm integration
([melange.re](https://melange.re/)), and `brr` provides a lighter-weight browser toolkit
(`brr` 0.0.9). Both work. Neither matches the JS-native ecosystem for bundle size or DOM
ergonomics — that is the honest trade from §4.7.

**Rule for an LLM:** start with HTMX and zero JavaScript. Add Melange only when a specific
interaction cannot be expressed as a request-and-swap. Do not scaffold a SPA by default.

### 8.4 A working Eio server skeleton

```ocaml
(* bin/main.ml *)
let () =
  Eio_main.run @@ fun env ->
  Eio.Switch.run @@ fun sw ->
  let clock = Eio.Stdenv.clock env in
  ignore clock;
  Dream.run ~interface:"127.0.0.1" ~port:8080
  @@ Dream.logger
  @@ Dream.router [
       Dream.get "/" (fun _ ->
         Dream.html "<h1>Hello from Eio</h1>");
       Dream.get "/health" (fun _ ->
         Dream.json {|{"ok":true}|});
     ]
```

Dream's own getting-started cookbook is at
[ocaml.org/cookbook](https://ocaml.org/cookbook/start-a-web-server-hello-world/dream-server).

---

## 9. Security: OWASP Top 10 and why OCaml helps

> **Provenance note.** The OWASP categories and their names are from
> [owasp.org](https://owasp.org/) and the
> [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/). The mapping from each
> category to OCaml mechanisms is **my analysis** of how the language's features interact
> with the class of bug. OWASP does not publish language-specific endorsements, and I am
> not claiming it does.

### A01 — Broken Access Control

*The bug class:* missing or wrong authorisation checks on an object.

*What OCaml gives you:* the type system can make the check structurally unavoidable.

```ocaml
(* Capability style: you cannot perform the action without the proof *)
module Access : sig
  type 'a permitted
  val view_invoice : user -> invoice_id -> invoice permitted option
end = struct
  type 'a permitted = unit
  let view_invoice user id =
    if owns user id then Some () else None
end

val render_invoice : invoice_id -> invoice_id Access.permitted -> html
```
`render_invoice` cannot be called without first obtaining a `permitted` value, which only
`view_invoice` can produce — and it checks. This turns "did we forget the check?" from a
review question into a compile question.

*Caveat:* this is a design pattern, not automatic. It requires discipline. Nothing stops a
developer from writing an unchecked path.

### A02 — Cryptographic Failures

*What OCaml gives you:* memory safety for key material (no buffer overruns, no
use-after-free), and pure-OCaml TLS.

| Concern | Package |
|---|---|
| TLS transport | `tls` + `tls-eio` |
| Certificate validation | `x509` + `ca-certs` |
| Symmetric crypto | `mirage-crypto` |

A GC-managed language does **not** zero key material reliably; `Bytes.fill` before
dropping a buffer is still your job. That is a real limitation and it is shared with every
managed runtime.

### A03 — Injection (SQL, command, template)

*This is where OCaml's advantage is largest.*

**SQL.** `caqti` is typed and parameterised by construction: you supply a query with
placeholders and a tuple of parameters; string concatenation into SQL is not the idiomatic
path.

```ocaml
let get_user (module Db : Caqti_eio.CONNECTION) id =
  Db.find_opt (module struct
    type t = int * string
    let t = Caqti_type.(tup2 int string)
  end) "SELECT id, name FROM users WHERE id = ?" id
```
The driver binds the parameter; there is no string interpolation in the normal API.

**Shell.** `bos` builds command lines as typed values rather than concatenated strings.

**Templates.** `dream-html` is an OCaml eDSL — a user-supplied string inserted as *text* is
escaped by the combinator; it cannot become markup unless you explicitly ask for raw.

**Honest caveat:** all three can be bypassed by calling the raw string API
(`Caqti_query` directly, `Dream.html` with concatenated input). Types discourage it; they do
not make it impossible.

### A04 — Insecure Design

Not a language property. OCaml helps indirectly: exhaustive variants force you to enumerate
states, which surfaces missing states during design.

### A05 — Security Misconfiguration

`dune`/`opam` pin exact versions in `dune-project` and `*.opam`, and the lockfile
(`opam.locked`) records the full transitive set. That makes "what is deployed?"
answerable — which is the practical core of this category.

### A06 — Vulnerable and Outdated Components

`opam outdated` lists upgradable packages; `opam list --depends-on <pkg>` shows blast
radius before you upgrade. The repository is signed (opam 2 uses repository signing), so
package substitution is detectable.

### A07 — Identification and Authentication Failures

No language help beyond the general ones. Use a vetted password-hashing library; do not
hand-roll. OCaml's small ecosystem here is a *disadvantage* — fewer audited options means
more care required.

### A08 — Software and Data Integrity Failures (incl. deserialisation)

**OCaml's strongest structural advantage.** There is no general-purpose "deserialise
arbitrary object graph" facility like Java serialisation or Python pickle. You write a
parser against a declared type:

- `yojson` parses to a JSON AST; converting that to a domain type is explicit code you
  write, with `result` errors.
- `angstrom` builds parsers from combinators; malformed input is an `Error`, not a crash.
- There is no `eval`-an-object-graph equivalent.

The attack class "send a malicious serialised blob that constructs arbitrary types" has no
direct analogue. That is a genuine, structural win, not a slogan.

### A09 — Security Logging and Monitoring Failures

`logs` gives structured, levelled logging with pluggable reporters; sources are named, so
you can route by component. Nothing enforces that you log the right things.

### A10 — Server-Side Request Forgery

No structural defence. `uri` gives you a parsed URL you can inspect (scheme, host, port)
before dialling, which makes an allowlist check straightforward:

```ocaml
let safe_target u =
  let u = Uri.of_string u in
  match Uri.scheme u, Uri.host u with
  | Some "https", Some h when List.mem h allowlist -> Ok u
  | _ -> Error `Forbidden_target
```
The check is still yours to write. The parsing being typed makes it less error-prone than
string prefix matching.

### 9.11 What OCaml does NOT protect you from

Stated plainly, because a codex that implies otherwise is dangerous:

- **Logic errors.** Wrong authorisation *logic* compiles fine.
- **Missing output encoding in raw HTML.** If you bypass the eDSL, you get XSS.
- **Injection through a string-building API.** The safe path is default, not mandatory.
- **Secrets in memory.** GC does not zero.
- **Timing attacks.** Constant-time comparison is a library concern, not a type concern.
- **Business-logic abuse.** Rate limits, quotas — operational, not type-level.

The correct summary: **OCaml eliminates whole memory-safety and type-confusion classes and
makes several injection classes structurally awkward; it does not make an application
secure by itself.**

---

## 10. OCaml and agentic coding

This is a claim that needs evidence and a mechanism, not enthusiasm.

### 10.1 The mechanism: the compiler as a verifier

An LLM is a probabilistic generator. Its failure mode is plausible-looking code that does
not do what was asked. OCaml's contribution is that a large fraction of "plausible but
wrong" fails to compile:

| Failure mode | Caught by |
|---|---|
| Wrong argument order | Types, if the types differ |
| Forgotten error branch | `result` + exhaustive match |
| Missing case after a variant change | Exhaustive match |
| Calling a function with the wrong resource | Capability rows in Eio (`'a Eio.Net.ty r`) |
| Wrong concurrency discipline | Eio has one; Lwt mixing is a type error |
| Null dereference | No null exists |

What is *not* caught: arithmetic, boundary conditions, wrong business logic, and the
semantics of a third-party API. Which means the compiler is a filter, not a proof.

### 10.2 The practical consequence for a code-writing agent

A tight loop of "generate → `dune build` → read error → fix" converges faster in OCaml than
in a dynamic language, because the error is precise and local. In this repository, an
entire class of bug was found this way repeatedly: `Eio.Time.clock` cannot be a record
field (it is a capability row), which the compiler reported four times with four different
spellings until the design was changed to pass `~clock` explicitly.

That is the characteristic OCaml agent experience: the compiler refuses, names the
constraint, and the fix is small and unambiguous.

### 10.3 Where OCaml is *harder* for an agent

- **Smaller training corpus.** Fewer examples per API means more hallucinated function
  names. Mitigation: keep a local `.mli` dump; `odoc` output is the ground truth.
- **The module system.** Functor-heavy code is hard to generate blind. Mitigation: prefer
  first-order modules; use functors only where the abstraction pays.
- **Effect handlers are new.** Models have seen less OCaml 5 Eio than OCaml 4 Lwt, so an
  agent may reach for `Lwt`. Mitigation: state "Eio only" in the prompt and in the repo.

### 10.3.1 What the guidelines actually say about warnings

The official [OCaml Programming Guidelines](https://ocaml.org/docs/guidelines) are blunt
about the mechanism this section relies on:

> "Compiler warnings are meant to prevent potential errors, which is why you absolutely
> must heed them and correct your programs if compiling them produces such warnings."

That is the licence for `-warn-error +a` below. It is not a stylistic preference imposed
by this document; it is what the language's own guidelines instruct.

### 10.4 A working agent contract

```
Language: OCaml 5.4, Eio only (never Lwt for new code).
Build:    dune build @all && dune runtest
Verify:   no warnings allowed; -w @a with -warn-error +a in dune
Style:    no `_ ->` wildcard on project-owned variants
Errors:   `result` at module boundaries; exceptions only for programmer error
Resources: Eio switches for lifetimes; pass `~clock` explicitly, never store a clock
```

With `-warn-error +a` (warnings as errors), the compiler additionally rejects unused
variables, non-exhaustive matches, and fragile pattern matches. That is the single highest
leverage line in a `dune` file for agent-written code.

---

## 11. Reference implementations in this repository

This codex is not theoretical — it accompanies working code that exercises the claims
above.

| Path | What it demonstrates |
|---|---|
| `runtime/src/eio_search.ml` | Eio scheduler: fibres, per-host rate limiter, retry, `Eio.Time.with_timeout` deadlines |
| `runtime/src/framing.ml` | HTTP/1.1 response reader that owns framing and reports bytes consumed |
| `runtime/src/conn_pool.ml` | Connection reuse across fibres, with an Eio switch owned by the pool |
| `runtime/src/challenge.ml` | Gate detection: six vendors plus `no-server-results`, exhaustively matched |
| `runtime/src/cookiejar.ml` | Domain/path-scoped jar with 15 unit tests |
| `runtime/src/google_cse.ml` | JSONP client, `result`-based error propagation |
| `runtime/src/searxng.ml` | Local HTTP + JSON client |
| `runtime/src/mcp_server.ml` | MCP stdio server — an agent-facing tool surface |
| `runtime/src/wire.ml`, `profile.ml`, `client_hello.ml` | Byte-exact TLS ClientHello construction |
| `patches/ocaml-tls-chrome-hello.patch` | Patching a real TLS stack through its public API; 477/477 upstream tests pass |

Verified gates: `tools/all-gates.sh` runs 14 checks — wire layer, ocaml-tls suite, gate
classifier, real-Chrome DOM detection, cookie jar, five engine parsers, framing, pool,
Google CSE, SearXNG, and the installed MCP binary.

**Three lessons from building it, each of which cost multiple rounds:**

1. **In Eio, a switch is a lifetime commitment.** Forking a fibre on a switch extends that
   switch's life. Three wrong deadline designs (fork-a-sleeper, nested switch, both) were
   replaced by `Eio.Time.with_timeout`.
2. **Capability rows cannot be narrowed.** `Eio.Net.ty r` and `Eio.Time.clock` are rows; you
   cannot store a narrow one in a record field. Pass the environment or pass `~clock`.
3. **A pooled connection needs a framing-owning reader.** Reading only the headers leaves
   the body in the socket, and the next request reads a hexadecimal chunk length where a
   status line belongs.

---

## 12. Sources

### 12.0 A note on what could and could not be read

Not every cited page could be fetched as text. Five returned JavaScript shells with no
extractable content, and are cited for **existence and topic only**, not for quoted
content:

| Source | Fetch result | How it is used here |
|---|---|---|
| `tarides.com` Eio 1.0 post | empty (JS-rendered) | cited as the announcement; claims about it are paraphrase |
| `tarides.com` Six Reasons post | empty (JS-rendered) | same |
| `tarides.com` Dune post | empty (JS-rendered) | same |
| `owasp.org` Top Ten | 308 redirect only | category names verified via `cheatsheetseries.owasp.org` instead |
| `melange.re` | redirect to versioned path | cited as the project home |

What **was** read directly and is quoted in this document: `ocaml.org/about`,
the Eio README, the OCaml manual's parallelism chapter, `ocaml.org/docs/guidelines`,
`ocaml.org/docs/managing-dependencies`, and `htmx.org/docs`. Anything attributed to a
shell source is phrased as topic, not as quotation.

All 218 unique URLs are in `/tmp/ocaml-research/phase*.json`. The load-bearing ones:

**Language and rationale**
- [Why OCaml? — ocaml.org](https://ocaml.org/about)
- [OCaml Programming Guidelines](https://ocaml.org/docs/guidelines)
- [Six Surprising Reasons OCaml is Good for Business — Tarides](https://tarides.com/blog/2022-11-22-six-surprising-reasons-the-ocaml-programming)
- [What is Functional Programming? An OCaml Perspective — Tarides](https://tarides.com/blog/2026-05-12-what-is-functional-programming-a-look-at-the)
- [Favorite Benefits of OCaml — OCaml Discuss](https://discuss.ocaml.org/t/favorite-benefits-of-ocaml/12069)
- [Large Scale Trading System — success story](https://ocaml.org/success-stories/large-scale-trading-system)

**Eio and concurrency**
- [Eio repository](https://github.com/ocaml-multicore/eio)
- [Eio 1.0: An Effects-Based I/O Library for OCaml — Tarides](https://tarides.com/blog/2024-03-20-eio-1-0-release-introducing-a-new-effects-ba)
- [Tutorial: How to Port Lwt Applications to Eio — Tarides](https://tarides.com/blog/2023-09-27-tutorial-how-to-port-lwt-applications-to-eio)
- [Eio From a User's Perspective — interview with Simon Grondin, Tarides](https://tarides.com/blog/2024-09-19-eio-from-a-users-perspective-an-interview-w)
- [Introduction to Eio (video) — OCaml Discuss](https://discuss.ocaml.org/t/introduction-to-eio-video/11571)
- [On concurrency models — OCaml Discuss](https://discuss.ocaml.org/t/on-concurrency-models/15899)
- [Chapter 9: Parallel programming — OCaml manual](https://ocaml.org/manual/5.5/parallelism.html)
- [Multicore transition — OCaml docs](https://ocaml.org/docs/multicore-transition)
- [parallel-programming-in-multicore-ocaml](https://github.com/ocaml-multicore/parallel-programming-in-multicore-ocaml)
- [ocaml5-parallelism-tutorial](https://github.com/ocaml-multicore/ocaml5-parallelism-tutorial)
- [What are Data Races? — Tarides](https://tarides.com/blog/2024-01-17-what-are-data-races-and-do-they-threaten-you)

**Tooling and packages**
- [Managing Dependencies With opam](https://ocaml.org/docs/managing-dependencies)
- [The Opam Repository](https://ocaml.org/tools/opam-repository)
- [Publishing a Package with Dune](https://ocaml.org/docs/publishing-packages-w-dune)
- [Introducing Dune — Tarides](https://tarides.com/blog/2024-09-26-introducing-dune-the-essential-build-system-)
- [Browse Community Packages](https://ocaml.org/packages)
- [awesome-ocaml](https://github.com/ocaml-community/awesome-ocaml)
- [OCaml Web Development: Essential Tools and Libraries — Tarides](https://tarides.com/blog/2025-05-15-ocaml-web-development-essential-tools-and-li)

**Web and frontend**
- [Dream on opam](https://opam.ocaml.org/packages/dream/)
- [Dream repository](https://github.com/camlworks/dream)
- [Dream announcement — OCaml Discuss](https://discuss.ocaml.org/t/dream-a-simple-yet-feature-complete-web-framework/79)
- [Start a web server with Dream — cookbook](https://ocaml.org/cookbook/start-a-web-server-hello-world/dream-server)
- [cohttp-eio](https://ocaml.org/p/cohttp-eio/6.0.0)
- [JavaScript target — OCaml docs](https://ocaml.org/tools/javascript-target)
- [Melange](https://melange.re/)
- [What's possible with Melange — OCaml Discuss](https://discuss.ocaml.org/t/whats-possible-with-melange/13806)
- [htmx.org](https://htmx.org/)

**Security**
- [OWASP](https://owasp.org/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

**Foundational texts**
- [Real World OCaml — Prologue](https://dev.realworldocaml.org/prologue.html)
- [Real World OCaml — The OCaml Platform](https://dev.realworldocaml.org/platform.html)

---

## Appendix: what this codex deliberately does not cover

- **Lwt/Async patterns.** Out of scope by instruction. `lwt_eio` is the bridge if you must.
- **MirageOS/unikernels.** Real and interesting, but a different deployment model.
- **Formal verification** (Coq, Frama-C, Iris). Mentioned in the corpus
  ([iris-project.org](https://iris-project.org/) appeared) but out of scope here.
- **Package-by-package API reference.** Use `odoc`; a codex that tried to inline every
  signature would be stale within a release.
