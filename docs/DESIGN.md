# Keymap Trainer — Design Notes

Status: initial brain dump.
Facts and stated intent only.
Features get fleshed out in a later pass.

## Concept

At its core, Keymap Trainer is a generic interface.
It shows you a keyboard, and you can load a keymap into it.

## Keymaps

- A keymap is just data.
- You can pull in literal keymap files from other programs.
- You can also define your own.
- You can manage them (list, edit, etc.).

### Importance

Importance is authored in the keymap file/schema.
It is static, ships with the keymap, and is the same for every user.
This is distinct from confidence, which is dynamic and per-user — see below.

- Every binding gets the same default importance value.
- A user can define specific bindings as more or less important than the default.
- A keymap may also have an enabled/disabled section, so bindings can be included in or excluded from training without deleting them.

Open: what scale does importance use?
A small ordinal enum is easier for a human to author by hand than a float.

### Sources

The app may ship with some keymaps built in.
Beyond that, keymaps can be pulled in from anywhere.

- Anyone can host a keymap — a JSON file, or whatever format — at a URL.
- The app fetches that URL and pulls it in as a keymap.
- We may host our own keymaps at an endpoint, which ultimately is just serving a JSON file.

This makes keymap distribution a hosting problem rather than an app problem, and means third parties can publish keymaps without us being involved.

Two constraints fall out of fetching arbitrary URLs from a browser:

- **CORS.** A browser can only fetch a remote file if that host sends permissive CORS headers.
Plenty of hosts will not, including some obvious ones like a raw file in a private repo.
A paste-the-JSON box and a local file picker cover the gap and are cheap to build, so remote fetch should be one of several import paths rather than the only one.
- **Trust.** A fetched keymap is untrusted input.
It needs schema validation on the way in, and a schema version field so old published keymaps keep working as the format moves.

Open: do fetched keymaps get cached locally, and if so, how does a user refresh one when the host updates it?

## Keyboard view

- By default, the keyboard repeats your keyboard inputs back to you and shows you whether the input matches a given key.
- A binding is stored as an array of one or more chords.
An array of length one is not a special case — the same detection path handles 1, 2, 3, or more.

Storing arrays from the start is free and avoids a migration later, but it makes the *data model* uniform, not the *matching*.
A single chord resolves as soon as the keys go down.
A sequence needs a pending state, a timeout window, and ambiguity resolution — the awkward case being a prefix that is itself a complete binding, e.g. VS Code's `Ctrl+K` is bound and is also the prefix of `Ctrl+K Ctrl+S`, which forces a wait on the timer before the short binding can fire.

So: adopt the array representation now, defer the multi-step matcher.

## Training mode

- By default, training mode shows you a keyboard command along with its combo.
You hit the combo, and it moves on.
- Over time it starts showing the command *without* the combo, and you have to guess.
- If you get it wrong, it shows you the command, then moves on.

### Two dials

Selection is driven by two separate outputs, not one:

1. **Frequency** — how often a binding comes up at all.
2. **Presentation** — whether the combo is shown or hidden when it does come up.

A binding at mid confidence should come up often *and* be hidden.
A binding at high confidence should come up rarely but always hidden.

### Confidence

Confidence is dynamic, learned, and per-user.
It is separate from importance from the start.

- A confidence score is held internally, on a 0 to 1 scale.
- Confidence alters the chance that a command is shown without its combo.
- Bindings above a high confidence threshold, say 90%, start to get shown less frequently.
- There are weights that change how much all of this happens.
- Weights are adjustable via presets and via a slider (a slider with presets).

#### How confidence moves

A rolling ratio of successes versus failures over the last N attempts is tracked as a second variable.
The ratio is recency-windowed and fast-moving; confidence is cumulative and slow-moving.
Holding both is deliberate.

The ratio does not set confidence directly — it modulates the step size applied to confidence on each attempt.

- Default step: 0.05.
- Higher ratio shrinks the step toward 0.01.
- Worse ratio pushes the step toward a higher value.
- Minimum increase: 0.01.
- Minimum decrease: 0.03.

The asymmetric floors mean a miss has more impact than a success, which reinforces the bindings being missed.
At high confidence, where the increase sits at its 0.01 floor, one miss costs three successes to recover.

Open questions on this:

- What is N?
The window is per binding, so a large N (50–100) needs thousands of reps per keymap before it is meaningful, and is computed over a nearly empty window until then.
A small N (5–10) reacts faster.
- What is the cold-start rule for the first few attempts, before the window fills?
- Does the ratio modulate the decrease as well as the increase, or only the increase?
Modulating both makes a struggling binding volatile in both directions.
Modulating only the increase keeps the asymmetry clean.
- Does confidence decay with wall-clock time, or only on attempts?
As described it only moves on attempts, so an untouched binding holds its score indefinitely.
Time decay would mean storing a last-seen timestamp alongside the score.

#### Shape

(Maybe ignore this.)
Just for the sake of visualization — general idea, not literal functionality — imagine a bell curve, the shape only, not literal values.
The right of the curve is low confidence, the middle is mid, and the left is high confidence.
At the start, the curve ignores the left side.
As specific bindings become high confidence, the left side fills in.
The vibe of this should be tunable based on the values above.

### Importance versus confidence

The two pull in opposite directions on a binding that is both high importance and high confidence: importance argues to keep it in rotation, confidence argues to retire it.
Which wins needs to be a stated rule rather than an accident of whatever the arithmetic produces.

## Architecture

The app is entirely local.
There are no servers for communication.

The only thing resembling a backend is an optional endpoint hosting our own keymaps, which is just serving a static JSON file.

### Storage

Preferences, session state, and performance history are stored in session storage and local storage.

Two things follow from that:

- Progress is per browser, per device.
It does not sync, and clearing site data wipes it.
An export/import of progress covers this without needing a server, and is worth having early since it also makes the training data inspectable while we are tuning the weights.
- Local storage holds strings and has a size ceiling in the low megabytes.
Per-attempt history for a large keymap could approach that, so whether we store full attempt logs or only rolling aggregates is a real decision.
It ties directly to the open question about window size N.

## Tech

- Svelte.
- Tailwind CSS is optional — undecided.
- Claude writes most of it, but the code should hold to conventions that make it easy for human collaborators to work in.

## Open questions

- Is "keymap" its own first-class concept in the app, or just a file format?
- Which external keymap formats do we import first?
- Do we cache fetched keymaps locally, and how does a user refresh a stale one?
- Do we store full attempt logs or only rolling aggregates?
- What scale does importance use?
- What are the weight presets?
- Tailwind CSS: yes or no?
- What does MVP include and exclude?
