<img src="assets/icon.png" width="64" height="64" alt="">

# Spoolman skill

![Version](https://img.shields.io/github/v/tag/rgstephens/spoolman-skill?label=version&sort=semver)

An agent skill that adds 3D printer filament orders to
[Spoolman](https://github.com/Donkie/Spoolman). Paste an Amazon order, an
order email, a Bambu Lab store page or a few product titles. The agent shows
you the spools it will add, and creates them when you say yes.

The agent only reads the order and writes down what you bought. The
[`spoolctl`](https://github.com/rgstephens/spoolman-ctl) CLI does the parts
that must be exact: one spool per physical spool, the price split per spool,
matching your filaments and Spoolman's catalogue, and skipping orders that
were already added.

```
You: [pastes a Bambu Lab order for a PLA Basic 10-pack]

Claude: Bambu Lab store us100000000000000001 · 2026-11-20
         #  Qty  Vendor     Material  Colour            Weight  Price  Filament
         1  1×   Bambu Lab  PLA       Jade White        1 kg    8.59   #3 PLA Basic
         2  1×   Bambu Lab  PLA       Sunflower Yellow  1 kg    8.59   new: Sunflower Yellow (catalogue)
         …
        10  1×   Bambu Lab  PLA       Black             1 kg    8.59   #2 PLA Basic

        That's 10 spools, 6 new filaments. Create them?
```

## Requirements

- `spoolctl` 0.2.0 or later:
  ```sh
  brew install rgstephens/tap/spoolctl
  ```
  This adds the Homebrew tap [rgstephens/homebrew-tap](https://github.com/rgstephens/homebrew-tap).
  Binaries for macOS, Linux and Windows are also on the
  [releases page](https://github.com/rgstephens/spoolman-ctl/releases).
- `SPOOLMAN_URL` set to your Spoolman, for example
  `export SPOOLMAN_URL=http://spoolman.local:7912`.
- Once per Spoolman, `spoolctl init`. It adds three text extra fields to
  spools (`order_number`, `order_line`, `source`) that duplicate checks use.

No API key is needed: the agent reads the order itself.

## Install

### Claude Code plugin

```
/plugin marketplace add rgstephens/spoolman-skill
/plugin install spoolman@spoolman-skill
```

### Any agent, with [skills.sh](https://skills.sh/rgstephens/spoolman-skill/spoolman)

```sh
npx skills add rgstephens/spoolman-skill
```

### As a plain skill

Copy [`skills/spoolman`](skills/spoolman) into your skills folder, for example:

```sh
git clone https://github.com/rgstephens/spoolman-skill
cp -R spoolman-skill/skills/spoolman ~/.claude/skills/
```

The same `SKILL.md` works with other agents that read skills. Its frontmatter
also carries OpenClaw metadata (required binary, env var and Homebrew install).

## Use

Paste the order and ask, for example: "Add this to Spoolman". The skill:

1. writes a plan of what you bought;
2. runs `spoolctl import --plan … --dry-run` and shows you the table;
3. asks you to confirm, then creates the spools.

If an item matches no filament exactly, for example SUNLU "Silk PLA+ Gold" when
the catalogue has "Silk 2.0 Gold", the agent shows you the close matches and
asks which one is right. Pasting an order again creates only spools that are
missing.

## Releases

Push a `v*` tag. The release workflow writes the version into `SKILL.md` and
`plugin.json`, creates a GitHub release, and publishes the skill to ClawHub if
the `CLAWHUB_API_TOKEN` secret is set.

## License

MIT
