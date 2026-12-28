# Encrypted-Execution-Website

Website for Encrypted Execution: <https://encrypted-execution.com>

Encrypted Execution is the execution analogue of homomorphic encryption:
homomorphic encryption acts on encrypted data; Encrypted Execution executes
encrypted executables without decrypting them.

## Contents

- `index.html` — home page: the idea, how it works, current PHP 8.5 and
  WordPress 7.2 capabilities/evidence, preprints, and whitepaper. PHP/WordPress
  source snapshots: PHP `48b6ef7` and WordPress `191440b`, merged December 26,
  2026; kernel/preprint status updated December 28, 2026.
- `whitepaper.html` — the whitepaper (July 27, 2025) as a readable, printable
  web edition with diagrams; only the implementation/update framing is current
  as of December 28, 2026. The original thesis and historic body are preserved.
- `whitepaper.pdf` — the original July 27, 2025 PDF, unchanged.
- `style.css` — shared styles for both pages.

## Preprints

Four preprints, CC BY 4.0, by Archishmat Gore, independent researcher
([ORCID 0009-0002-4098-4377](https://orcid.org/0009-0002-4098-4377)).
Encrypted Execution is the project, not an affiliation. Evasive Linux v2.0
and Encrypted Linux v2 manuscripts are prepared but not yet published.

- *Live-Patching as Moving-Target Defense* (Evasive Linux) —
  [DOI 10.5281/zenodo.25402888](https://doi.org/10.5281/zenodo.25402888)
- *Measuring Exploit-Gadget Entropy Under Binary Diversification* (EnVisen) —
  [DOI 10.5281/zenodo.25428398](https://doi.org/10.5281/zenodo.25428398)
- *Encrypted Linux: Per-Build ABI Scrambling as a Binding-Denial Mechanism* —
  [DOI 10.5281/zenodo.25435266](https://doi.org/10.5281/zenodo.25435266)
- *A Private Dialect of PHP: Full-Surface Lexical and Grammar Scrambling
  Against Code Injection* —
  [DOI 10.5281/zenodo.25582268](https://doi.org/10.5281/zenodo.25582268)

## Scope

The capability section links exact source snapshots and public tests. The PHP
and WordPress results cover finite, tested closures, not universal correctness
for arbitrary programs. The homomorphic analogy is about execution binding,
not conventional cryptographic confidentiality or authorization. The retired
legacy Go-pipeline image is explicitly non-protective and does not share the
current PHP image's guarantees.

Current kernel code (December 28, 2026): Evasive Linux continuously replaces
livepatch generations with randomized entry placement for one function
(body bytes not randomized, trap on immediate predecessor entry only, not a
secrecy claim); Encrypted Linux scope is six active mechanisms (v3) / four
(v2), 131 distinct errno values, 20.2–52.3% TCG syscall-loop overhead,
direction-only. Unpublished revisions are not claimed as published.
