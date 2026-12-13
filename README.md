---
license: cc-by-4.0
pretty_name: 'Indian Cars: Every Variant, Priced and Sourced'
language:
  - en
tags:
  - automobiles
  - india
  - cars
  - prices
  - tabular
size_categories:
  - 1K<n<10K
---

# Indian Cars: Every Variant, Priced and Sourced

The data behind [VariantWise](https://variantwise.com): 1,681 variants of 231 car models from 27 brands on sale in India, every one with its price, trim, engine and gearbox and a controlled feature vocabulary, plus the road tax tables for 25 states and 95 cities that turn those prices into on-road figures. It covers the cars on the site today, and grows as brands are added.

**Data as of 2026-12-13.** The always-current files are at [variantwise.com/data](https://variantwise.com/data).

## How to credit

CC BY 4.0: free to use, share and build on, including commercially, as long as you credit VariantWise with a link. Paste whichever fits:

```text
Data: VariantWise (variantwise.com), CC BY 4.0
```

```html
Data: <a href="https://variantwise.com/data">VariantWise</a>, CC BY 4.0
```

```markdown
Data: [VariantWise](https://variantwise.com/data), CC BY 4.0
```

Every row of `catalogue.csv`, and every variant in `catalogue.json`, carries a `url` to that variant's own page. If you republish rows, keep that column: it is the credit, and it takes your readers to the full specification.

## Cite

```bibtex
@misc{variantwise_2026,
  author = {{VariantWise}},
  title = {Indian Cars: Every Variant, Priced and Sourced},
  year = {2026},
  howpublished = {\url{https://variantwise.com/data}},
  note = {Data as of 2026-12-13. Licensed CC BY 4.0}
}
```

## Files

| File | What it holds |
| --- | --- |
| `data/catalogue.json` | Every model with its engines, trims (full feature set) and variants with prices and links |
| `data/catalogue.csv` | One flat row per variant, with a `source` and `url` column, for spreadsheets |
| `data/road-tax.json` | Road tax tables for 25 states and 95 cities, each rate with its source, confidence and verification date |

## How the data is made

- Every price and specification traces to a source. When sources disagree, the manufacturer's own site wins, always.
- Road tax rates are transcribed from state acts, gazettes and notifications, and each carries the instrument it came from, a confidence grade and the date it was verified. Scope is an individual buyer's first private car.
- Where a figure could not be verified it is absent rather than guessed. An absent state or field is a fact about what is known, not an oversight.
- Imagery is excluded: the photographs are the manufacturers' property.

The full method: https://variantwise.com/methodology

## Reading the data

- Prices follow each market's `priceStyle`. For India that is `lakh`: a price of `14.49` means Rs 14.49 lakh (Rs 14,49,000), ex-showroom.
- `variantId` is unique only within its model. Always pair it with `modelId`.
- Trim `features` use a controlled vocabulary: graded values rather than yes or no flags, so a field can say what a car actually has.

## Corrections

Spotted an error, or built something with this? Tell us: hello@variantwise.com
