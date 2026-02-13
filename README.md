# Refactoring-as-Propositions: Proved Refactoring of Hybrid Systems via Proved Refinements

This repository contains the KeYmaera X proofs of the case studies.

Files:
- `acas.kyx` from [KeYmaeraX-projects](https://github.com/LS-Lab/KeYmaeraX-projects/blob/b9d7cb584e8fd1c3cc4f30644e82ba12cbb1d6fe/acasx/acasx.kyx) with up-to-date syntax (and a shorter proof for Lemma 1)
    * Safe use case lower bound
    * Safe lower bound (takes a few minutes)
    * Theorem 1
    * Lemma 1 
- `corollary1.kyx`
    * immediate consequences of Theorem 1 and Lemma 1
    * Corollary 1 using local refinements
- `refactorings.kyx`: proves the time-triggered system safe via the refactorings (R1) to (R4)
    * Event-triggered system safe
    * R1, R2, R3, R4
    * R3\_aux, R4\_aux: trivial invariants for R3 and R4
    * R1-4: bundles all refactorings into one
    * Time-triggered system safe

The first two files correspond to Section 4.2, and the last to Section 4.3.

The source code is accessible [online](https://github.com/LS-Lab/KeYmaeraX-release/tree/01a56e16029ccfacc816fa11a5700644d677932a) while the compiled file can be found in the [release](https://github.com/EnguerrandPrebet/Refactoring-as-Propositions/releases/tag/1.0).

To check the KeYmaera X proofs of a file, WolframEngine must be installed and activated. The licence is free (https://wolfram.com/developer-license).

run the following command:
```sh
java -jar keymaerax.jar prove --tool WolframEngine file.kyx
```
The file `corollary1.kyx` should be executed after `acas.kyx` as it depends on Theorem 1 and Lemma 1.
