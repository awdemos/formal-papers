# Formal Papers & PaperLib

**Formal Papers** is an open collection of machine-checked formalizations of mathematical and computer science papers in **Lean 4**, built on **PaperLib**, a shared library of reusable definitions, structures, and theorems. This repository contains PaperLib itself; the formalized papers live in separate period-based repositories.

This repository is a fork of the upstream project at [`google-deepmind/formal-papers`](https://github.com/google-deepmind/formal-papers). Upstream is the canonical source for PaperLib and for the downstream paper repositories; links below point there unless noted otherwise.

Formalizing a research paper often requires background theory that is not yet available in Mathlib (Lean's community mathematics library) or other shared libraries. Sharing these AI-generated formalizations and PaperLib reduces that burden. PaperLib builds on [Mathlib](https://github.com/leanprover-community/mathlib4), [TauCeti](https://github.com/TauCetiProject/TauCeti), [cslib](https://github.com/leanprover/cslib), and [cslib-frontier](https://github.com/cslib-community/cslib-frontier): it is broader and less curated. Over time, material will be removed from PaperLib as the upstream libraries cover it.

## Megatheorems

When a paper invokes a well-known theorem whose proof would require substantial missing theory, PaperLib states it as a **megatheorem**: a tagged declaration backed by a private Lean axiom. The declaration carries the attribute `@[megatheorem]`, and declarations that transitively depend on it are tagged `@[megatheorem_corollary]`.

Because the backing axiom is visible to Lean's kernel, `lake exe axioms` (an audit tool that lists the axioms a declaration relies on) and `#print axioms` report the exact dependencies per paper. Those dependencies are recorded automatically in `formalization.yaml`. When a megatheorem is later proved, its axiom is discharged and downstream theorems drop the dependency.

## Expect Mistakes

The Lean code, documentation, and per-paper notes here were generated autonomously by AI systems, and we expect mistakes.

**What is checked:** proofs are accepted by the Lean 4 kernel, and no proof uses `sorry` (Lean's placeholder for a goal that has not been proved).

**What is not checked:**

- Definitions and theorem statements can still misstate, oversimplify, specialize, or otherwise diverge from the intended informal mathematics.
- Megatheorem declarations are unproved statements of results from the literature, so a misformulation there is not caught by proof checking and can affect downstream results.
- If a work exists in multiple versions, we may not have formalized the most recent one.

**About the per-paper notes:** the formalization notes in each paper's `README.md` record discrepancies found while translating informal statements into Lean 4. These often come from omitted standing conventions, implicit domain assumptions, or translation mistakes, and should not be read as claims of errors in the source papers.

Treat everything here as an experimental research artifact. Verify definitions, statements, and axiom dependencies before relying on them.

## Quickstart

**Prerequisites:** `git`, `curl`, and [elan](https://github.com/leanprover/elan), the Lean toolchain manager:

```bash
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
```

### 1. Build and check a single formalized paper

You do not need to clone this repository. Sparse-checkout (a git feature that populates only part of a repository) just the paper you want from its period repository, for example `arXiv:2407.14091` in [`formal-papers-2024`](https://github.com/google-deepmind/formal-papers-2024):

```bash
git clone --filter=blob:none --sparse https://github.com/google-deepmind/formal-papers-2024
cd formal-papers-2024
git sparse-checkout set arxiv/2407.14091
cd arxiv/2407.14091

# Fetch prebuilt caches for Mathlib, TauCeti, and PaperLib, then compile
lake exe cache get
lake build
```

`lake` is Lean's build tool. `lake exe cache get` downloads prebuilt dependencies so you do not have to compile them; if no cache is available for a given dependency, a plain `lake build` compiles it from source instead.

<details>
<summary>Optional axiom, linter, and module-system checks</summary>

```bash
# Audit duplicate declarations and axioms across the paper (verified PaperLib
# megatheorems are allowed)
lake exe axioms --root Papers
lake exe axioms --module Papers.arxiv_2407_14091.MainTheorem

# Inspect a single theorem's axioms directly
printf 'import Papers.arxiv_2407_14091.MainTheorem\n#print axioms Papers.arxiv_2407_14091.minDegreeAt_le_choose_of_sized_intersecting\n' | lake env lean --stdin

# Run Lean linters (style and correctness checks) and the `module` opt-in check
lake exe runLinter --no-build Papers.arxiv_2407_14091.MainTheorem
lake exe module-system Papers.arxiv_2407_14091.MainTheorem
```

</details>

### 2. Browse or search PaperLib

Clone this repository if you want to search PaperLib or build a library module. The helper scripts under `scripts/` cover setup, searching, and scaffolding; `python3` is needed for the search script.

```bash
git clone --filter=blob:none https://github.com/awdemos/formal-papers
cd formal-papers
bash scripts/bootstrap.sh
# Optional: `lake exe cache get` also downloads the prebuilt PaperLib cache

python3 scripts/search_paper_lib.py --carriers LeibnizAlgebra
python3 scripts/search_paper_lib.py --topics Analysis
lake build --no-ansi -q PaperLib.Analysis.SpecialFunctions.AbelIteration.Basic
```

### 3. Formalize a paper or contribute

See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Organization of this repository

This repository is a single Lake package defining the shared PaperLib library. It does not contain the formalized papers themselves:

- **`PaperLib/`**: shared, source-agnostic Lean 4 modules, configured by the root `lakefile.toml`.
- **`annotations/PaperLib/`**: bibliographic annotations paired one-to-one with `PaperLib/` modules, using [literature-links](https://github.com/mathlib-initiative/literature-links).
- **`scripts/`**: utilities for searching PaperLib, fetching prebuilt caches, and scaffolding or checking formalizations.

## Organization of downstream `formal-papers-*` repositories

Formalized works live in separate repositories split by publication period. Unlike this repository, a `formal-papers-<period>` repository has **no root `lakefile.toml`**: each work is an independent, standalone Lake package in its own subdirectory, pinning a revision of PaperLib from this repository.

- **Single-year repositories** (`formal-papers-2000` onward): works live under `{arxiv,journals,books,other}/<id-or-slug>/`, for example `arxiv/2407.14091/`.
- **Multi-year repositories** (`formal-papers-1990s` and earlier): works live under `<year>/{arxiv,journals,books,other}/<id-or-slug>/`, where `<year>` is the publication year or, for works before the Common Era, a negative-style label such as `bce300` for 300 BCE. For example, `1954/journals/hoffman-taussky-normal-matrices-1954/`.

Each work directory contains its own `lakefile.toml`, [`formalization.yaml`](https://github.com/mathlib-initiative/formalization.yaml), and Lean files under `Papers/<mod_id>/`.

<details>
<summary>All period repositories</summary>

- [`formal-papers-2026`](https://github.com/google-deepmind/formal-papers-2026)
- [`formal-papers-2025`](https://github.com/google-deepmind/formal-papers-2025)
- [`formal-papers-2024`](https://github.com/google-deepmind/formal-papers-2024)
- [`formal-papers-2023`](https://github.com/google-deepmind/formal-papers-2023)
- [`formal-papers-2022`](https://github.com/google-deepmind/formal-papers-2022)
- [`formal-papers-2021`](https://github.com/google-deepmind/formal-papers-2021)
- [`formal-papers-2020`](https://github.com/google-deepmind/formal-papers-2020)
- [`formal-papers-2019`](https://github.com/google-deepmind/formal-papers-2019)
- [`formal-papers-2018`](https://github.com/google-deepmind/formal-papers-2018)
- [`formal-papers-2017`](https://github.com/google-deepmind/formal-papers-2017)
- [`formal-papers-2016`](https://github.com/google-deepmind/formal-papers-2016)
- [`formal-papers-2015`](https://github.com/google-deepmind/formal-papers-2015)
- [`formal-papers-2014`](https://github.com/google-deepmind/formal-papers-2014)
- [`formal-papers-2013`](https://github.com/google-deepmind/formal-papers-2013)
- [`formal-papers-2012`](https://github.com/google-deepmind/formal-papers-2012)
- [`formal-papers-2011`](https://github.com/google-deepmind/formal-papers-2011)
- [`formal-papers-2010`](https://github.com/google-deepmind/formal-papers-2010)
- [`formal-papers-2009`](https://github.com/google-deepmind/formal-papers-2009)
- [`formal-papers-2008`](https://github.com/google-deepmind/formal-papers-2008)
- [`formal-papers-2007`](https://github.com/google-deepmind/formal-papers-2007)
- [`formal-papers-2006`](https://github.com/google-deepmind/formal-papers-2006)
- [`formal-papers-2005`](https://github.com/google-deepmind/formal-papers-2005)
- [`formal-papers-2004`](https://github.com/google-deepmind/formal-papers-2004)
- [`formal-papers-2003`](https://github.com/google-deepmind/formal-papers-2003)
- [`formal-papers-2002`](https://github.com/google-deepmind/formal-papers-2002)
- [`formal-papers-2001`](https://github.com/google-deepmind/formal-papers-2001)
- [`formal-papers-2000`](https://github.com/google-deepmind/formal-papers-2000)
- [`formal-papers-1990s`](https://github.com/google-deepmind/formal-papers-1990s)
- [`formal-papers-1980s`](https://github.com/google-deepmind/formal-papers-1980s)
- [`formal-papers-1970s`](https://github.com/google-deepmind/formal-papers-1970s)
- [`formal-papers-1960s`](https://github.com/google-deepmind/formal-papers-1960s)
- [`formal-papers-1950s`](https://github.com/google-deepmind/formal-papers-1950s)
- [`formal-papers-1940s`](https://github.com/google-deepmind/formal-papers-1940s)
- [`formal-papers-1930s`](https://github.com/google-deepmind/formal-papers-1930s)
- [`formal-papers-1920s`](https://github.com/google-deepmind/formal-papers-1920s)
- [`formal-papers-1910s`](https://github.com/google-deepmind/formal-papers-1910s)
- [`formal-papers-1900s`](https://github.com/google-deepmind/formal-papers-1900s)
- [`formal-papers-1800s`](https://github.com/google-deepmind/formal-papers-1800s)
- [`formal-papers-1700s`](https://github.com/google-deepmind/formal-papers-1700s)
- [`formal-papers-1600s`](https://github.com/google-deepmind/formal-papers-1600s)
- [`formal-papers-1500s`](https://github.com/google-deepmind/formal-papers-1500s)
- [`formal-papers-pre1500`](https://github.com/google-deepmind/formal-papers-pre1500)

</details>

## Reporting Issues

- **Paper-specific discrepancies and author notes:** file an issue in that work's `formal-papers-<period>` repository using its **Report Discrepancy / Author Note** issue template, or open a [discrepancy report in `formal-papers`](https://github.com/google-deepmind/formal-papers/issues/new?template=discrepancy-report.yml) if you are unsure where it belongs.
- **`PaperLib`, tooling, build or cache bugs, or general feedback:** open an issue in the upstream [`formal-papers`](https://github.com/google-deepmind/formal-papers/issues) repository. If you are working from this fork and your report concerns local changes, open it here instead.

Including the source work (`arXiv` ID or DOI), repository path, and affected Lean module or declaration name helps with triage. Pull requests fixing issues are welcome; see [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

All code and documentation in `formal-papers` and `formal-papers-<period>` are licensed under the [Apache License, Version 2.0](LICENSE). Only formalizations of permissively licensed works (such as CC BY, CC0, MIT, Apache-2.0, or public domain) are published, and the works themselves are not redistributed.

This is not an officially supported Google product.
