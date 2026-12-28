# DEBRIEF-math-abc

A DEBRIEF mission record (protocol https://github.com/Nervous-Machine/DEBRIEF) for **The claimed proof of the abc conjecture released by OpenAI on 12 December 2026 as a paper and a Lean development**.

**Standing.** Certified 0. Accepted 0. Refuted 0. Open gaps 3. This record is at tier zero: the claim and its public artifacts are pinned, the checks still owed are listed, and nothing has been run or read yet. The first contribution is open.

This claim is on the public claims board, https://math-board.nervousmachine.com, which shows its stage, who has contributed, and what it needs next.

## The problem

Take positive whole numbers a, b and c with no common factor and a + b = c. The radical of abc is the product of the distinct primes dividing a, b or c. The conjecture says that for every epsilon above zero there are only finitely many such triples with c larger than the radical raised to the power one plus epsilon.

Source: https://en.wikipedia.org/wiki/Abc_conjecture (posed: Masser and Oesterlé (1985)).

A third-party formalization of the problem statement exists: `FormalConjectures/Wikipedia/ABC.lean` in github.com/google-deepmind/formal-conjectures at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89` (blob `5c7f7f258146e9ada6d122aca58af6ff7611981e`). It is the natural reference for whether a claimant's Lean theorem states this problem.

## The claim

**OpenAI (an unnamed internal model)**, using an unnamed internal OpenAI model, submitted 2026-12-12 at https://github.com/openai/math/blob/main/history.md.

The paper gives an explicit upper bound for c divided by the radical to the power one plus epsilon, and for rational epsilon an algorithm for the least such bound. A separate argument claims the conjecture by bounding the number of dyadic ranges of logarithmic height that contain exceptional triples. The explicit bound uses a truncated height inequality from a companion paper on Vojta's conjecture, and the whole family builds on a theory the repository calls arithmetic tensor geometry. Third parties who built on the Lean development report that its main statement is word for word the one in formal-conjectures, and that they found it at commit 0a7d702 of the repository. The repository's own notes say some of its unformalized results could have issues, and it withdrew three unrelated papers in October 2026 after a sign error.

Artifacts, pinned:

- a public repository: github.com/openai/math at commit 0364b3e06d1c3b91010358658966a9ae79491f15 (2026-12-26); licence Apache-2.0; 256817 Lean files; no lakefile at the root
- a PDF write-up: https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf (1020947 bytes, git blob 9fbc934a8af2529c1290aea23c8103e26763cafd at the pinned commit)

Status on the problem page as of 2026-12-28: not an Erdős problem; DeepMind formal-conjectures lists the statement as open.

## What is owed

Each open gap is in `ASKS.md` with what closes it and who could act. In order:

1. **The Lean development has not been built or kernel-checked by anyone outside the claimant** (EG1): A rerun of the Lean build on an independent machine, written down first.
2. **Do the formal statements say what the problem asks?** (EG2): A reading of the formal statement against the problem as posed, by someone who did not write it.
3. **No independent mathematician has reported reading the proof, and there is no referee report** (EG3): Someone in the field reads it and says, under their name, what holds and what does not.

## Contributing

- **Rerun** (if there is a Lean development): copy `prereg_rerun.yaml`, fill in your predictions, register it with `tools/prereg.py register` from the protocol repository and commit it *before* running anything. Run. Report with the **Rerun report** issue form; it becomes a `rerun` cycle under your name.
- **Read**: a trace (reading guide) does not exist yet. Writing one is itself a `trace` cycle. Once it exists, the **Semantic read** form takes signatures and refusals.
- **Anything else**: open a plain issue.

Rules and templates: https://github.com/Nervous-Machine/DEBRIEF/blob/main/CONTRIBUTING.md. Every contribution is one dated cycle under your own name and goes into `CITATION.cff` and the next release.

## Layout

```
ledger/abc.json   the ledger (protocol 0.1.0)
claim.yaml            the pinned claim this record was opened from
SCORECARD.md / ASKS.md  generated from the ledger
prereg_rerun.yaml     a pre-registration template for the first rerun (unregistered)
cycles/               contributed cycles, one file each
```

## Words

This record never calls the claim proved, verified or a theorem. It records what was claimed, what was checked by whom under what rule, and what is still open. Nothing here has standing until a cycle gives it one.
