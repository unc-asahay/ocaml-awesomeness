# OCaml Awesomeness

<p align="center">
  <b>A codex of OCaml knowledge that an LLM can actually be loaded with — and a human can actually read.</b><br/>
  <sub>Eio only. No Lwt. Every package claim verified against the live opam repository.</sub>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#whats-inside">What's inside</a> ·
  <a href="#why-this-exists">Why this exists</a> ·
  <a href="#how-it-was-made">How it was made</a> ·
  <a href="#references">References</a>
</p>

---

## Quick start

**Read it as a page** — open [`index.html`](index.html). No build step, no server, no
network. It is one self-contained file: inline CSS, inline JS, zero external assets.

**Feed it to a model** — load [`CODEX.md`](CODEX.md) as context. 756 lines, 12 sections,
written so an LLM produces correct OCaml instead of hallucinated APIs.

```bash
git clone https://github.com/unc-asahay/ocaml-awesomeness.git
cd ocaml-awesomeness
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

**Host it** — GitHub Pages serves the repo root, because the page *is* `index.html`.

---

## What's inside

| Section | What you get |
|---|---|
| **1. What OCaml is** | The language in one page: HM inference, the module system, OCaml 5 domains vs effects |
| **2. Why Eio and not Lwt** | The function-colouring problem, why direct style suits generated code, and the one thing Lwt still has |
| **3. Benefits, with mechanisms** | Seven benefits, each with *why it is true* — not "OCaml is fast" but the actual reason |
| **4. Costs and honest cons** | Eight real costs: ecosystem size, functor curve, effect-handler maturity, dune lock-in, debugging, compile times, frontend weakness, no data-science stack |
| **5. Type system as a tool** | Make illegal states unrepresentable, `option` over null, `result` at boundaries, exhaustive match as a worklist, abstract types, phantom types |
| **6. The opam package list** | **68 packages across 12 categories**, every name/version/synopsis verified with `opam show` |
| **7. Build and tooling** | opam switches, dune layout, publishing, and the private-`--build-dir` trap |
| **8. Architecture** | Frontend/backend shape, **why HTMX** (four reasons specific to OCaml), how JavaScript fits (none → Melange → js_of_ocaml) |
| **9. OWASP Top 10** | All ten categories, each mapped to the OCaml mechanism that helps — plus §9.11, what it does *not* protect you from |
| **10. Agentic coding** | The compiler-as-verifier mechanism, a working agent contract, and where OCaml is *harder* for an agent |
| **11. Reference implementations** | Real code with three lessons that each cost multiple rounds |
| **12. Sources** | Every claim traceable, including a table of sources that could not be read |

Plus [`REFERENCES.md`](REFERENCES.md): **351 third-party sources** in 20 categories, with the
search queries that surfaced them.

---

## Why this exists

Most "awesome OCaml" lists are link dumps. Most OCaml tutorials assume you already know
which concurrency library to use — and half of them assume Lwt, which is the wrong answer
for new code on OCaml 5.

This codex takes a position and defends it:

- **Eio, not Lwt.** Direct style beats monadic promises for humans *and* for generated code,
  because there is no function colouring to propagate. Lwt appears only as marked `LEGACY`
  context — `lwt_eio` is here because it is the documented migration bridge.
- **Every package claim is checked.** `opam show <pkg> -f version,synopsis` against a real
  repository. Names that do not exist are named as non-existent so nobody installs a
  hallucination.
- **The costs are as prominent as the benefits.** A reference that only lists advantages is
  marketing, and an LLM trained on marketing writes bad code.

---

## Who this is for

**LLMs and coding agents.** Load `CODEX.md`. It gives the model the API surface, the idioms,
and the failure modes in one pass — plus an explicit contract in §10.4 for what "correct" means.

**Engineers evaluating OCaml.** Read §2, §4 and §9 first. Those are the three sections where
the decision actually gets made.

**Teams already on OCaml.** §6 is a package shortlist you can paste into a `dune-project`.
§5 is a set of patterns worth adopting even if you disagree with the rest.

---

## How it was made

Twenty search queries, run **one at a time** with randomised pauses of 7–15 seconds and a
longer 25–40 second break every fourth query. Results were written to disk after each query,
so an interruption loses at most one.

```
queries: 20    hits: 399    unique URLs: 351
```

**Then the claims were checked.** Package facts came from `opam show`, not from search
snippets. Five sources returned JavaScript shells with no extractable text — those are listed
in the codex as discovery-only, not quoted. Where a claim is a measurement taken on a real
host, the document says "measured here".

The codex was corrected against its own sources more than once. Two examples that changed the
text:

- A quotation attributed to ocaml.org turned out to be paraphrased from memory. It now reads
  **"a combination of efficiency, expressiveness, and practicality that is matched by no
  other language"** — the sentence that is actually on the page.
- Eio's own first line is **"Eio — Effects-Based *Parallel* IO for OCaml"**. The word
  *parallel* is load-bearing: it is what separates Eio from a single-core event loop.

---

## References

[`REFERENCES.md`](REFERENCES.md) lists **351 third-party sources** across 20 categories —
official documentation, the package repository, engineering blogs, academic papers,
security guidance, HTMX write-ups, AI-assisted-engineering pieces, and more.

Nothing in it points at this repository. These are external sources only.

---

## Contributing

Corrections are the most valuable contribution, especially:

- **A package fact that is wrong.** Check it with `opam show` and open an issue with the output.
- **A claim without a source.** Point at the section; it will be sourced or removed.
- **A benefit that does not hold.** The cons section exists to be accurate, not decorative.

Please keep the Eio-only scope. PRs that add Lwt as a recommendation will be declined; PRs
that add Lwt as clearly-marked migration context are welcome.

---

## License

MIT — see [`LICENSE`](LICENSE).

The page loads no external assets and phones home to nothing. What you clone is what runs.
