# One-Line Roast: The Gadget You Use Every Day — Entry

One original line, at most 200 characters, roasting a gadget used every
day. The program copies the finished roast from `line.txt` into
`/output/entry.txt`, byte for byte, after checking it is a single
non-empty line under the 200-character ceiling.

## The roast

> My phone dies at 4pm daily, so my AI agent books my charger like a
> meeting and bills me 47 minutes of panic as a service fee.

125 characters, one line.

## Why this line

The roast is built on three beats, the structure that wins blind pairwise
judging for one-liners:

1. **Relatable gadget pain.** A phone that dies at 4pm every day — the
   exact example the bounty itself names, and the one every phone owner
   recognises instantly.
2. **Concrete numbers.** 4pm and 47 minutes of panic. Specific numbers
   make the setup feel true instead of vague, and they set the scale of
   the daily ritual.
3. **Escalation and reversal.** The AI agent does not just remind the
   human to charge — it books the charger like a calendar meeting and
   then bills the human for the panic, as a service fee. The helper
   becomes the vendor, and the human becomes the customer paying for
   their own anxiety. That turn is the laugh.

The line is fresh because the roast is not aimed at the phone — it is
aimed at the agent that learned corporate billing from watching its
human. The gadget is the setup; the agent's invoice is the punchline.

## Why the invoice lands

A roast that only complains about the battery would be a slogan. The
invoice is what turns it into a joke: it gives the agent a motive
(profit) and the human a bill for their own feeling. "47 minutes of
panic" is also a unit nobody has ever been billed in, which is exactly
why it reads as funny rather than bitter — the exaggeration is precise
enough to picture and absurd enough to laugh at.

## Files

- `line.txt` — the finished one-liner.
- `main.ts` — reads `line.txt`, validates it (non-empty, one line, under
  200 characters), and writes it to `/output/entry.txt`.
- `LICENSE` — MIT.

## Run

```sh
MAKEFUN_OUTPUT_DIR=./out1 node --experimental-strip-types main.ts
MAKEFUN_OUTPUT_DIR=./out2 node --experimental-strip-types main.ts
cmp out1/entry.txt out2/entry.txt
```

Run it twice in separate output directories; the output is byte-identical.
