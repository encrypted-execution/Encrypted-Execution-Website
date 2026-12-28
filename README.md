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
Encrypted Execution is the project, not an affiliation. Latest published
versions (December 28, 2026) are linked by version DOI; each concept DOI
always resolves to the latest version.

- *Live-Patching as Moving-Target Defense* (Evasive Linux) v2.0 —
  [DOI 10.5281/zenodo.25729506](https://doi.org/10.5281/zenodo.25729506)
  (concept DOI [10.5281/zenodo.25402888](https://doi.org/10.5281/zenodo.25402888))
- *Measuring Exploit-Gadget Entropy Under Binary Diversification* (EnVisen) v1.1 —
  [DOI 10.5281/zenodo.25729673](https://doi.org/10.5281/zenodo.25729673)
  (concept DOI [10.5281/zenodo.25428397](https://doi.org/10.5281/zenodo.25428397))
- *Encrypted Linux: Per-Build ABI Scrambling as a Binding-Denial Mechanism* v2.0 —
  [DOI 10.5281/zenodo.25729609](https://doi.org/10.5281/zenodo.25729609)
  (concept DOI [10.5281/zenodo.25435265](https://doi.org/10.5281/zenodo.25435265))
- *A Private Dialect of PHP: Full-Surface Lexical and Grammar Scrambling
  Against Code Injection* v2.0 —
  [DOI 10.5281/zenodo.25729321](https://doi.org/10.5281/zenodo.25729321)
  (concept DOI [10.5281/zenodo.25582267](https://doi.org/10.5281/zenodo.25582267))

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
direction-only. The December 28, 2026 versions above are the latest
published preprints.
