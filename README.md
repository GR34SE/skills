## Skills

```sh
npx skills add GR34SE/skills --skill '*'
```

### [talk-to-me-nicely](skills/talk-to-me-nicely/SKILL.md)

Communication rules for your agent. Replaces defensive, disclaimer-heavy replies with a straight answer and a clear next step.

```sh
npx skills add GR34SE/skills --skill talk-to-me-nicely
```

### [degreaser](skills/degreaser/SKILL.md)

Fight slop code. Checks your code against 18 slop patterns, from swallowed errors to tests that test their own mocks. Runs before every pull request.

```sh
npx skills add GR34SE/skills --skill degreaser
```

### [effect-ts-is-king](skills/effect-ts-is-king/SKILL.md)

Maximize use of the Effect API and its ecosystem instead of writing local abstractions.

```sh
npx skills add GR34SE/skills --skill effect-ts-is-king
```

### [rip-van-winkle](skills/rip-van-winkle/SKILL.md)

No legacy APIs or syntax in new code. Makes the agent look up the current LTS, stable versions, built-in APIs and language features before it writes, instead of trusting training data.

```sh
npx skills add GR34SE/skills --skill rip-van-winkle
```

### [tidy-worktrees](skills/tidy-worktrees/SKILL.md)

Puts every git worktree in `<repo>/.worktrees/<branch>` and tells which worktrees are safe to remove.

```sh
npx skills add GR34SE/skills --skill tidy-worktrees
```

### [pr-description](skills/pr-description/SKILL.md)

Writes a pull request body a reviewer can judge in a minute: the reason, the change, before and after evidence, what was checked, and a risk table that is always visible.

```sh
npx skills add GR34SE/skills --skill pr-description
```
