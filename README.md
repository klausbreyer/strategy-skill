# strategy

An agent skill that acts as a sparring partner for strategy work: product, engineering, team, or company.

It follows Richard Rumelt (diagnosis, crux, guiding policy, coherent action) and Will Larson's [Crafting Engineering Strategy](https://craftingengstrategy.com/) (policy types, policy tests, operations).

## What it does

- Checks first whether a strategy is needed at all.
- Interviews you through diagnosis, crux, policies, operations, and actions, one question at a time.
- Decides on purpose whether the strategy needs a crux, and tests the crux if it does.
- Tests every guiding policy: applicable, enforced, defensible opposite, cost, backtest.
- Reviews an existing strategy or helps write a new version of one.

## Install

With [skills.sh](https://skills.sh):

```sh
npx skills add klausbreyer/strategy-skill
```

Or copy `skills/strategy` into your agent's skills directory, for example `~/.claude/skills/strategy`.

## Layout

```
skills/strategy/SKILL.md                    the skill
skills/strategy/references/house-style.md   conventions for the written document
```

## License

MIT
