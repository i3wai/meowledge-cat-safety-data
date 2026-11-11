# Meowledge Cat Safety Data

Open datasets of cat food safety and plant toxicity, compiled by [Meowledge](https://meowledge.app/). Every verdict is traced to a named veterinary or regulatory source, and each row carries the quoted lines from that source.

Canonical page (use this URL when citing): [https://meowledge.app/data](https://meowledge.app/data)

Version **1.0**, updated **2026-11-05**.

This repository contains only the published data files. It is not the Meowledge website or app source.

## Files

| File | Rows | What it is |
| --- | ---: | --- |
| `can-cats-eat.json` / `can-cats-eat.csv` | 39 | Common human foods, each with a safe / caution / toxic verdict, portion or dose note, signs, onset, and sources |
| `plants.json` / `plants.csv` | 56 | Plants with a toxic or deadly verdict, the toxin, signs, onset, and sources |
| `cat-safe-plants.json` / `cat-safe-plants.csv` | 22 | Houseplants, cut flowers and herbs the ASPCA lists as Non-Toxic to cats, with the quoted line from each ASPCA plant page. This records what the source publishes; it is a narrower claim than a Meowledge verdict |

JSON is the canonical shape (including source quotes). CSV is a flatter extract for spreadsheets.

These files are educational reference data. They are not a diagnosis, and they are not a substitute for veterinary care. If a cat has eaten something dangerous, contact a veterinarian or a pet poison hotline.

## Licence and citation

Licensed under [CC BY 4.0](LICENSE). You may reuse the data, including commercially, as long as you give credit.

Suggested citation:

```
Meowledge, Cat Safety Data v1.0 (2026-11-05), https://meowledge.app/data, CC BY 4.0
```

A link back to [https://meowledge.app/data](https://meowledge.app/data) is not required by the licence, but it is how we know the data is being used.

## Corrections

If you spot an error, email [hello@meowledge.app](mailto:hello@meowledge.app). Corrections are recorded on the [methodology](https://meowledge.app/methodology) page, and the dataset version date is updated when a file changes.
