# Keymap Trainer — Design Notes

Status: initial brain dump. Facts only. Features get fleshed out in a later pass.

## Concept

At its core, Keymap Trainer is a generic interface. It shows you a keyboard, and you
can load a keymap into it.

## Keymaps

- A keymap is just data.
- You can pull in literal keymap files from other programs.
- You can also define your own.
- You can manage them (list, edit, etc.).

## Keyboard view

- By default, the keyboard repeats your keyboard inputs back to you and shows you
  whether the input matches a given key.
- Multi-key combos need to be considered — e.g. how VS Code supports chords, where
  multiple keypresses within a specified time count as one binding.
  - Deferred for MVP.

## Training mode

- By default, training mode shows you a keyboard command along with its combo. You
  hit the combo, and it moves on.
- Over time it starts showing the command *without* the combo, and you have to guess.
- If you get it wrong, it shows you the command, then moves on.

### Confidence

- A "confidence" score is held internally.
- Confidence alters the chance that a command is shown without its combo.
- There are weights that change how much this happens.
- Weights are adjustable via presets and via a slider (a slider with presets).

## Tech

- Svelte.
- Tailwind CSS is optional — undecided.
- Claude writes most of it, but the code should hold to conventions that make it easy
  for human collaborators to work in.

## Open questions

- Is "keymap" its own first-class concept in the app, or just a file format?
- Which external keymap formats do we import first?
- What exactly does the confidence score compute over, and how does it decay?
- What are the weight presets?
- Tailwind CSS: yes or no?
- What does MVP include and exclude, beyond deferring chords?
