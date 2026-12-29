# Meowledge Cat Safety Data

Open datasets of cat food safety, plant toxicity, and cat behavior, compiled by [Meowledge](https://meowledge.app/). Every verdict and behavioral finding is traced to a named veterinary, regulatory, or peer-reviewed source, and each entry carries the quoted lines from that source.

Canonical page (use this URL when citing): [https://meowledge.app/data](https://meowledge.app/data)

Version **1.1**, updated **2026-12-28**.

This repository contains only the published data files. It is not the Meowledge website or app source.

## Files

| File | Rows | What it is |
| --- | ---: | --- |
| `can-cats-eat.json` / `can-cats-eat.csv` | 39 | Common human foods, each with a safe / caution / toxic verdict, portion or dose note, signs, onset, and sources |
| `plants.json` / `plants.csv` | 56 | Houseplants, garden plants, and cut flowers with a safe (22), toxic (25), or deadly (9) verdict, the toxin, signs, onset, and sources |
| `cat-safe-plants.json` / `cat-safe-plants.csv` | 22 | Houseplants, cut flowers and herbs the ASPCA lists as Non-Toxic to cats, with the quoted line from each ASPCA plant page. This records what the source publishes; it is a narrower claim than a Meowledge verdict |
| `food-plant-comparisons.json` / `food-plant-comparisons.csv` | 27 entries / 110 rows | Preparation and form risk tables for 18 foods and lookalike/part disambiguation tables for 9 plants, plus source-reconciliation evidence notes |
| `cat-behaviors.json` / `cat-behaviors.csv` | 8 guides / 48 signals | Evidence-backed cat behavior guides (staring, petting bites, licking, drooling, paw-on-face, bird chirping, signs of love, hissing and growling) with decoded signals, normal vs. red-flag tables, do/avoid lists, Q&A sections, veterinary checklists, verbatim sources, and a 5-part body-language reference chart |

JSON is the canonical shape (including source quotes and full structured sections). CSV is a flatter extract for spreadsheets.

These files are educational reference data. They are not a diagnosis, and they are not a substitute for veterinary care. If a cat has eaten something dangerous or shows sudden behavioral or medical changes, contact a veterinarian or a pet poison hotline.

## Licence and citation

Licensed under [CC BY 4.0](LICENSE). You may reuse the data, including commercially, as long as you give credit.

Suggested citation:

```
Meowledge, Cat Safety Data v1.1 (2026-12-28), https://meowledge.app/data, CC BY 4.0
```

A link back to [https://meowledge.app/data](https://meowledge.app/data) is not required by the licence, but it is how we know the data is being used.

## Corrections

If you spot an error, email [hello@meowledge.app](mailto:hello@meowledge.app). Corrections are recorded on the [methodology](https://meowledge.app/methodology) page, and the dataset version date is updated when a file changes.
