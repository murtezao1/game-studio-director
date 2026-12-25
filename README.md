# ![Game Studio Director — A Codex skill for game makers](docs/beacon.svg)

**Decide what to build next, what to cut and how to tell if it worked.**

Bring a pitch, a rough build or messy playtest notes. Game Studio Director helps solo developers and small teams choose one experiment that fits their time and budget.

## Try it in one evening

Open this folder in Codex and paste the prompt below. The direct [SKILL.md](SKILL.md) path was tested. Automatic selection and the skill picker are unverified.

> Read ./SKILL.md and follow it. I have one evening, $0 and a two-switch puzzle that works. Should I add ten levels? Give me one experiment, what to cut and a stop rule.

**Install for future projects** from the root of a verified local copy on macOS or Linux.

```sh
d="$HOME/.agents/skills/game-studio-director" && mkdir -p "$HOME/.agents/skills" && mkdir "$d" && cp -R SKILL.md references "$d/"
```

The command stops if the destination exists. If your setup uses `~/.codex/skills`, replace both occurrences of `.agents` with `.codex`. To remove the skill, move its installed folder outside the skills directory and restart Codex.

## One room, two lights

Both lights start dark. Each switch flips its own light. You get two moves to light both. **You pressed left. What’s your last move?**

![After left, one light is on. Left again turns both off and loses. Right turns both on and wins.](docs/two-lights.svg)

A terminal prototype lost on left–left and won on right–left and left–right, with a reset between runs. That checks the rules and reset. We still don’t know whether anyone wants another turn.

> **Director’s call** — Keep one room. Spend the next hour watching the first move.

**Proposed $0 playtest** · The designer watches five new players. Can four start unaided within 60 seconds?

- **Fewer than four** — Add one cue that the switches are pressable. Try again with five fresh players.
- **Four or more** — Watch for voluntary retries. If nobody experiments, try a bonus for matching a beat before adding rooms.

## Start wherever you are

![Choose a concept, shape one turn, prove it with a prototype, produce a finished segment and review the evidence.](docs/workflow.svg)

- **Blank page** — “Pitch three one-thumb games for commuters. Rank them by what I can test this weekend.”
- **Half-built game** — “Keep my engine and keyboard controls. Which feature can I cut without losing the feeling of piloting a ship?”
- **Launch week** — “The upgrade sometimes wipes saves. Give me a release decision, a fix owner and a regression test.”

Planning needs no extra packages. Building and testing still require your project tools, devices and players. Spending, outreach and publishing require explicit approval.

[Review guide](references/review.md) · [Acceptance exercises](tests/acceptance.md) · [MIT license](LICENSE)
