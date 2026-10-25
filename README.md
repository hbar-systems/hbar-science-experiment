# Science Experiment

A brain-app for [BrainFoundry](https://brainfoundry.ai) brains.

Created: 2026-05-20

**Log a five-field experiment into your own brain.**

Every event worth doing is an experiment. The five-field schema
(*hypothesis · prediction · method · result · critique*) keeps your
work honest — no "post and see," no result without a falsifiable
prediction, no closure without a critique.

This app is the smallest possible instrument for keeping that
schema as a lived habit instead of a markdown chore.

## Two modes

- **Log** — fill the five fields and a title. Optionally have your
  brain *tighten* the draft for falsifiability and clarity
  (one-shot rewrite, shown side-by-side with your original; you
  choose). Save writes one memory entry, tagged `open` if you only
  filled hypothesis/prediction/method, `closed` if you also filled
  result and critique.
- **Check** (v0.3.0, 2026-10-25) — your brain referees the entry
  against the five-field standard and shows a checklist: hypothesis
  is falsifiable (names what would refute it); prediction is
  quantitative, or binary with a deadline; method is reproducible
  (steps, inputs, seeds or data named); result is stated as measured
  (or exactly "not run yet"); critique names at least one weakness.
  The verdict is `ready` or the list of what is missing. Empty fields
  are refused before the brain is asked; "not run yet" always passes
  result; an empty field never passes, whatever the model says. The
  rubric prompt and the parser live in `rubric.js` (tested by
  `node test/rubric.test.js`).
- **Publish** — enabled only when the last Check said ready and
  nothing changed since. One `memory.write` to the episodic layer:
  `kind: artifact-candidate`, `status: proposed`, the five fields, a
  slug and the date, all in metadata. Nothing leaves the brain. On
  the box, `scripts/science-harvest.py` (hbar.world) turns candidates
  into draft folders under `repos/site/artifacts/<slug>/` for hbar's
  approval; approval = status flipped to `published` and pushed.
- **Ask** — grounded chat over your experiment corpus. *What's
  still open?* *Which predictions did I miss in March?* *What
  belief-updates have I logged about brain-app design?* **Keep
  this** saves notable brain answers into your memory.

## Install

In your brain: **Settings → Apps**, paste this repository's URL,
**Preview**, **Install**. The app adds a *Science* tab.

## How it works

The app carries no intelligence of its own. It borrows the host
brain's reasoner and memory through the brain-app `postMessage`
bridge:

- `llm.complete` — for *tighten* and *check* (Log) and grounded chat (Ask).
  Retrieval is restricted to the read-mode layers declared in
  `brain-app.yaml`. The app holds no key and picks no model.
- `memory.write` — one call per saved experiment, one per published
  candidate, and one per Keep-this from an Ask answer.

Until the operator clicks Save or Publish (Log) or Keep (Ask),
nothing touches the brain's memory.

Opened standalone — as a file, with no host brain — the app shows
a "no brain attached" message rather than fabricate.

## The schema, briefly

| Field | What it contains | Why it matters |
|---|---|---|
| Hypothesis | The claim the experiment tests | No event without a testable claim |
| Prediction | Falsifiable outcome with a number + deadline | "Post and see" is not acceptable |
| Method | The procedure / gates that execute it | A sequence of verifiable substeps |
| Result | What actually happened | Filled on completion, not before |
| Critique | Where the prediction was wrong, what the method missed | The belief update |

You don't need all five at once. An *open* experiment has the
first three. *Closed* has all five.

## Permissions

| Permission     | Why |
|----------------|---|
| `llm.invoke`   | tighten drafts, check against the standard, answer grounded questions over the experiment corpus |
| `memory.write` | save each experiment / artifact candidate / kept answer to its layer |

See `brain-app.yaml` for the full manifest.

## Build

None. `index.html` plus `rubric.js` (the standard as code) — no
dependencies, no CDN, no build step. A sovereignty claim shouldn't
ship third-party script. Test: `node test/rubric.test.js`.

## Part of hbar.science

`hbar.science` is the umbrella for epistemic rigor and AI-age
research protocols in the constellation. This app is the
operator-facing surface for logging events in the same schema
that gates research work (see `GATES.md`).

## License

AGPL-3.0 — see [`LICENSE`](./LICENSE). Brain-apps must be
license-compatible with the brain they install into.
