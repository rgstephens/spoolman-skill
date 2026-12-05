---
name: spoolman
description: Add 3D printer filament purchases to Spoolman. Use when the user pastes or forwards a filament order (Amazon order page, order email, Bambu Lab store page, receipt, or product titles) and wants the spools added to Spoolman, or asks whether an order was already added.
version: 0.1.0
metadata:
  openclaw:
    emoji: "🧵"
    homepage: https://github.com/rgstephens/spoolman-skill
    requires:
      bins:
        - spoolctl
      env:
        - SPOOLMAN_URL
    install:
      - kind: brew
        tap: rgstephens/tap
        formula: spoolctl
        bins:
          - spoolctl
---

# Add filament orders to Spoolman

You read the order and write a small JSON plan saying what was bought.
`spoolctl` does everything that has to be exact: one Spoolman spool per
physical spool, the price split per spool, matching the user's filaments and
Spoolman's catalogue, and skipping spools already imported. Don't do those
steps yourself, and don't call the Spoolman API directly.

## Before the first import

1. `spoolctl version` must print 0.2.0 or later. If `spoolctl` is missing or
   older, ask the user before running `brew install rgstephens/tap/spoolctl`
   (or `brew upgrade spoolctl`).
2. `SPOOLMAN_URL` must be set (for example `http://spoolman.local:7912`), or
   pass `--spoolman-url`. If it isn't, ask the user for the address.
3. If an import fails because extra fields are missing, ask the user before
   running `spoolctl init`. It adds three text fields to spools
   (`order_number`, `order_line`, `source`) once per Spoolman.

## Steps

1. **Write the plan** from the user's text (rules below) to a temporary file,
   such as `/tmp/spoolman-plan.json`. `spoolctl schema` prints the full JSON
   Schema if you need it.
2. **Preview:** `spoolctl import --plan /tmp/spoolman-plan.json --dry-run`.
   Show the user the table and the summary line exactly as printed.
3. **Ask** the user to confirm. Never create spools without a yes.
4. **Create:** `spoolctl import --plan /tmp/spoolman-plan.json --yes --json`.
   Report how many spools and filaments were created.

Add `--location "<place>"` to both commands if the user says where the spools
are stored.

## Writing the plan

```json
{
  "version": 1,
  "orders": [
    {
      "source": "amazon",
      "order_number": "112-0000000-0000000",
      "order_date": "2026-11-11",
      "currency": "USD",
      "items": [
        {
          "title": "SUNLU PLA+ 2.0 Filament 1.75mm, 4-Pack 4kg, Black",
          "brand": "SUNLU",
          "material": "PLA+",
          "product_line": "2.0",
          "spools_per_pack": 4,
          "quantity": 1,
          "net_weight_g": 1000,
          "line_total": 59.99,
          "colors": [{ "name": "Black" }]
        }
      ],
      "ignored_items": ["Digital kitchen scale"]
    }
  ]
}
```

Copy facts from the text; never guess. Leave out a field the text doesn't
give, and spoolctl uses its default (1.75 mm, 1000 g, quantity 1, today).

- **Orders:** one entry per order number. `source` is `amazon`, `bambu` (Bambu
  Lab store) or `other`. `order_date` is `YYYY-MM-DD`.
- **No order number** (a product page, a list of titles): ask the user for it.
  If they don't have one, add `--no-order` to both commands; spoolctl then
  derives an id from the date and items, so pasting the same text again the
  same day is still caught. `--order <id>` and `--date <YYYY-MM-DD>` set them
  from the command line.
- **Items** are only filament the user bought. Leave out recommendations,
  "items from your list", "customers also bought" and ads. Other things they
  bought (scales, nozzles, dryers) go in `ignored_items` by title.
- **brand:** as written (`SUNLU`, `Bambu Lab`, `eSUN`).
- **material:** the base material only: `PLA`, `PLA+`, `PETG`, `ABS`, `ASA`,
  `TPU`, `PLA-CF`. Never finish words.
- **product_line:** the line or finish words that come before the colour name
  in the catalogue: `Basic`, `Matte`, `Silk`, `2.0`, `Silk 2.0`, `High Speed`.
  Leave it out if there are none.
  SUNLU "PLA+2.0 Black" is material `PLA+`, product line `2.0`.
  SUNLU "Silk PLA+ Gold" is material `PLA+`, product line `Silk`.
- **spools_per_pack:** spools in one pack as sold (a "4-pack" is 4).
  **quantity:** how many packs were bought. **net_weight_g:** one spool's net
  weight (a 4 kg 4-pack is 1000).
- **line_total:** what was paid for the whole line, after item discounts,
  before tax and shipping. On a product page, the current price, not the
  "typical" or list price.
- **colors:** one entry if every spool is the same colour; otherwise exactly
  one entry per spool in the pack, in the order listed. `name` is the
  vendor's colour name without the line ("Gold", not "Silk Gold"). Add `code`
  for a vendor colour code ("Jade White (10100)" → name `Jade White`, code
  `10100`) and `hex` only if the text gives one.

## Results and exit codes

With `--json`, stdout is always exactly one JSON object with a `status`, even
on failure.

| Exit | status | What to do |
|---|---|---|
| 0 | `dry_run` | Show the table and summary; ask to confirm |
| 0 | `created` | Report what was created (`created.spools`, `summary`) |
| 0 | `nothing_to_do` | Tell the user the order is already in Spoolman |
| 1 | `error` | Show `error`. If spools were created before it failed, re-running the same command creates only the rest |
| 2 | `usage_error` | Your plan or command is wrong; `error` names the JSON path. Fix it and run again |
| 3 | `needs_review` | See below |
| 4 | `not_confirmed` | You ran without `--yes`; get the user's yes, then add `--yes` |

## Exit 3: a row needs review

spoolctl stops instead of guessing when an item matches no filament, or
several. The output lists the close ones:

```
⚠ row 1: no catalogue entry or filament is named "Silk Gold".
  Close ones; pin one in the plan, or use --allow-new to create it:
    external_id sunlu_pla+_silk2.0gold_1000_175_p (Silk 2.0 Gold)
    external_id sunlu_pla+_silklightgold_1000_175_p (Silk Light Gold)
```

Show the user the options and ask which one is right. Never pick one
yourself. Then either:

- set `"external_id": "<id>"` (a catalogue entry) or `"filament_id": <n>` (one
  of the user's filaments) on that item in the plan and preview again, or
- if none fits, add `--allow-new` to create a new filament from the plan.

## Notes

- Re-running an import is always safe: spools already created for the same
  order number and line are counted and skipped.
- Plans can come from stdin: `spoolctl import --plan - --dry-run < plan.json`.
- If the user prefers spoolctl to read the order text itself (needs
  `ANTHROPIC_API_KEY`): `spoolctl import order.txt --dry-run`.
