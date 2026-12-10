# A Proof of the He–Zhang Conjecture on Complete Forcing in (4,6)-Fullerenes

**Tianyi Xu and Hechun Yan** · Preprint v2.0 · 10 December 2026

[Read the paper (PDF)](he-zhang-fullerenes-preprint-v2.0.pdf) · [Zenodo archive](https://doi.org/10.5281/zenodo.25041472) · [Download all Lean sources (ZIP)](he-zhang-lean-artifact-v2.0.zip)

## How many edges must we mark?

Choose a set of edges before seeing a perfect matching. For every possible matching, the marked edges that belong to it must uniquely determine the entire matching. The smallest number of marks that works is the **complete forcing number**.

For every (4,6)-fullerene, we prove the [conjecture of He and Zhang](https://doi.org/10.1016/j.dam.2024.07.001). If the graph has $n$ vertices and its three face colour classes contain $q_A \ge q_B \ge q_C$ squares, then

$$
\operatorname{cf}(G) = \operatorname{Clar}(G) + \operatorname{Fries}(G)
= \frac{n}{2} + 2 + \frac{q_A-q_C}{3}.
$$

The paper also identifies this number with the maximum number of pairwise edge-disjoint frames of conformal cycles. An optimal packing can use face boundaries alone.

## Explore the proof

The [complete archive](he-zhang-lean-artifact-v2.0.zip) contains all 861 Lean source files, build scripts, verification records and independent Python checks. It is the original Zenodo v2.0 ZIP. Open `READING.md` for the mathematical argument and `PROOF-INDEX.md` to follow individual statements into the source.

Two entry files are also available to read online.

* [AllClasses.lean](AllClasses.lean) assembles the proof for all four distributions of squares.
* [Ver6.lean](Ver6.lean) gives the explicit formula and the values for both graphs in Example 17.

Build these files inside the extracted project so Lean can resolve their imports. Section 6 of the paper explains how a plane embedding supplies the finite input used by Lean. The frame packing corollary is proved in the paper.

## Run the Lean check

Install Lean 4.19.0 with Lake, Git, Bash, Python 3.9 or later, and shasum. From the directory containing the downloaded ZIP, run

```sh
unzip he-zhang-lean-artifact-v2.0.zip
cd Ver7-Lean
shasum -a 256 -c SHA256SUMS
cd sphere-lean
lake update
lake exe cache get
VERIFY_JOBS=4 bash verify.sh --ver6
```

A successful run ends with `Clean project build succeeded.` Reduce `VERIFY_JOBS` if memory is limited. The flag `--ver6` is the original name of the extended check in the v2.0 archive.

The README inside the ZIP predates assignment of the v2.0 DOI. It includes instructions for using an existing mathlib cache and reproducing the examples with Python. See `verification/ver6-clean.log` for the recorded build.

## Cite this version

Tianyi Xu and Hechun Yan (2026). *A Proof of the He–Zhang Conjecture on Complete Forcing in (4,6)-Fullerenes*. Preprint and Lean 4 proofs, version 2.0. Zenodo. [doi:10.5281/zenodo.25041472](https://doi.org/10.5281/zenodo.25041472).

[All versions](https://doi.org/10.5281/zenodo.24807284) · [Citation metadata](CITATION.cff)

The paper is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The accompanying proof code is distributed under the [MIT License](LICENSE).

## External Lean verification

On 10 December 2026, Is It Solved accepted the Lean 4.19.0 verification of the v2.0 proof. Its checker built the submitted project from source and found all 13 named theorems, including the main equality and explicit formula for finite spherical maps. The checked theorems use no `sorry` or `native_decide` and depend only on `propext`, `Classical.choice`, and `Quot.sound`. [View the accepted Lean receipt](https://isitsolved.com/lean/receipts/d37c684d6d56).
