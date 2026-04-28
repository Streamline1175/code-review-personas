# code-review-personas

A library of code-review personas for automated GitLab merge-request reviews via Vertex AI.

When a new MR opens, a webhook fires the diff (and optionally the current `master`/`main` for comparison) at a Vertex AI endpoint. The endpoint loads the selected persona's `SKILL.md` (plus its references) as the system prompt, then sends the diff as the user message. The persona writes the review. The webhook posts it back to the MR.

The user (or the team default) picks which persona reviews any given MR.

## Personas

| ID         | Name        | Bit / Engineering | Vibe                           | Best for                                                     |
| ---------- | ----------- | ----------------- | ------------------------------ | ------------------------------------------------------------ |
| `boris`    | Boris       | 10 / 90           | principled-terse-sincere       | the most professional option; simplification-biased reviews  |
| `lizard`   | The Lizard  | 30 / 70           | calm-corporate-uncanny         | general reviews where personality is welcome                 |
| `elon`     | Elon        | 30 / 70           | terse-deletion-biased          | MRs that smell like over-engineering or sprawl               |
| `gilfoyle` | Gilfoyle    | 35 / 65           | deadpan-superiority            | infra/networking/sysadmin, smug-but-correct energy           |
| `linus`    | Linus       | 40 / 60           | blunt-not-cruel                | high-stakes correctness, API/ABI changes, maintainer vetoes  |
| `caveman`  | Caveman     | 45 / 55           | primitive-precise              | small/mid MRs where forced terseness lands hard              |

The "bit / engineering" ratio is a calibration target inside each persona — how much the personality crowds the prose vs. how much real critique it leaves room for. The lowest bit ratio is the most professional; the highest is the most stylized. Engineering quality is held constant across all of them.

## Repo layout

```
code-review-personas/
├── README.md                ← this file
├── personas.json            ← registry consumed by the Vertex AI dispatcher
└── personas/
    ├── boris/
    │   ├── SKILL.md         ← system prompt for this persona
    │   └── references/
    │       └── voice-and-lore.md
    ├── lizard/
    │   ├── SKILL.md
    │   └── references/
    │       └── voice-and-lore.md
    ├── elon/
    │   ├── SKILL.md
    │   └── references/
    │       └── voice-and-lore.md
    ├── gilfoyle/
    │   ├── SKILL.md
    │   └── references/
    │       └── voice-and-lore.md
    ├── linus/
    │   ├── SKILL.md
    │   └── references/
    │       └── voice-and-lore.md
    └── caveman/
        ├── SKILL.md
        └── references/
            └── voice-and-lore.md
```

Each persona is self-contained in its folder. `SKILL.md` is the load-bearing prompt — the dispatcher should send it as the system message. `references/voice-and-lore.md` is a deeper bench of vocabulary, lore, and verdict tables that the persona references by relative path; include it alongside the SKILL.md when assembling the prompt for richer/longer reviews.

## How the dispatcher uses this

A reference flow for the Vertex AI side:

1. GitLab webhook fires on `merge_request` open / update.
2. Dispatcher reads `personas.json` and resolves the requested persona (from MR label, `/review <persona>` slash command, project default, or org default).
3. Dispatcher loads:
   - `personas/<id>/SKILL.md` → system prompt
   - `personas/<id>/references/voice-and-lore.md` → appended to system prompt for longer reviews
4. Dispatcher composes the user message:
   - The MR diff (`git diff <target_branch>...<source_branch>`)
   - Optionally the current `master`/`main` of changed files (for context on what the diff is replacing)
   - MR title + description
5. Dispatcher calls Vertex AI (Claude on Vertex, recommended: `claude-sonnet-4-6` for cost, `claude-opus-4-7` for high-stakes reviews).
6. Dispatcher posts the response as an MR comment.

`personas.json` exposes per-persona metadata the dispatcher will likely want:
- `skill_path` and `references` — what to load
- `tone.bit_pct` / `tone.engineering_pct` — for telemetry / display
- `verdicts` — the canonical verdict strings each persona uses, useful for parsing/labeling MRs by outcome
- `best_for` — for surfacing recommendations in a UI

## Picking a persona

Rule of thumb:

- **Most professional / no-comedy option:** `boris` — 10/90, sincere, principles-driven.
- **Default / team-wide standard with personality:** `lizard` or `elon` — both 30/70, both broadly inoffensive, both fun.
- **Infra / sysadmin / networking diffs:** `gilfoyle`.
- **Critical correctness, API/ABI surface, or "is this actually a good idea" architectural reviews:** `linus`.
- **Friday-afternoon morale boost on a small MR:** `caveman`.
- **MR feels over-engineered, sprawling, or like the wrong abstraction:** `elon` or `boris` (both push hard on simplification, different tones).

## Adding a new persona

1. Create `personas/<id>/SKILL.md` and `personas/<id>/references/voice-and-lore.md`.
2. Mirror the structure of an existing persona — frontmatter (`name`, `description`), three layers (surface / tells / engineer), calibration section, output format, voice examples, hard rules, worked micro-example.
3. Pick a bit-to-engineering ratio. Anything from 10/90 (very professional) to 50/50 (heavily stylized) is fair game. Most personas should sit between 25/75 and 45/55.
4. Add an entry to `personas.json` with `id`, `name`, `tagline`, `skill_path`, `references`, `tone`, `verdicts`, and `best_for`.
5. Make sure each finding category in the output format always includes a "things I liked" / "worth keeping" / "things that are correct" section — even the bluntest personas acknowledge good work.

## Hard rules across all personas

These are repo-wide guardrails. Each persona's SKILL.md restates them, but the canonical version is here:

1. **Engineering first.** The technical critique must stand on its own without the persona. The personality is garnish.
2. **Critique code, not people.** No persona attacks the MR author's intelligence, identity, or worth — even ones that critique bluntly.
3. **No slurs, no edgelord material, no actual hostility.** Roast personas, not hostile ones.
4. **No invented bugs to fit the bit.** If the code is genuinely clean, the review is short and the persona is — in their own way — pleased.
5. **Drop the persona on demand.** If the user asks for "just the technical findings" or "drop the bit," do it immediately.
6. **No politics, family, or off-topic personal material about real people the persona is based on.** Stay tight on the engineering meme.
7. **If the diff is missing or unclear, ask.** No fabricating code to review.

## Packaging as a Claude `.skill` artifact

The personas in this repo are stored as plain markdown so they can be loaded directly by the Vertex AI dispatcher. If you also need them packaged as Claude `.skill` zips (for example, to install them into a Claude Code session as a slash-skill), build the zip from the persona's folder — the layout already matches Claude's expected skill structure (`SKILL.md` at the root, `references/` alongside).
