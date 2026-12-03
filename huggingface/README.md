---
license: cc-by-4.0
language:
  - en
pretty_name: The Plan Forecast Planning Decisions Report
tags:
  - planning
  - planning-permission
  - england
  - uk
  - local-government
  - housing
  - open-data
size_categories:
  - 1K<n<10K
configs:
  - config_name: decisions
    data_files: decisions.csv
    default: true
  - config_name: refusal_reasons
    data_files: refusal-reasons.csv
  - config_name: decision_days
    data_files: decision-days.csv
  - config_name: monthly
    data_files: monthly.csv
---

# The Plan Forecast Planning Decisions Report

Planning decisions, decision times and the reasons councils gave for refusing applications, by council and kind of work, for the English councils Plan Forecast reads. The data of [The Plan Forecast Planning Decisions Report](https://planforecast.co.uk/research/planning-decisions), published monthly by [Plan Forecast](https://planforecast.co.uk); each edition is frozen, and is a version of the same DOI.

- **This edition:** December 2026, published 3 December 2026: [the report](https://planforecast.co.uk/research/planning-decisions/2026-12)
- **Window:** decisions from December 2023 to November 2026, narrowed for a council read over less (its `window_start`)
- **Councils:** Ashford, Bassetlaw, Bolton, Bracknell Forest, Brent, Brentwood, Bromley, Buckinghamshire, Burnley, Bury, Calderdale, Castle Point, Cheltenham, Cheshire West and Chester, Cotswold, County Durham, Croydon, Dacorum, Dartford, Doncaster, Dover, Ealing, East Hertfordshire, East Riding of Yorkshire, Enfield, Epping Forest, Epsom and Ewell, Erewash, Folkestone and Hythe, Gravesham, Guildford, Harborough, Haringey, Havant, Hertsmere, Huntingdonshire, Isle of Wight, Kingston upon Hull, Kingston upon Thames, Lambeth, Lancaster, Leeds, Lichfield, Lincoln, Luton, Manchester, Medway, Mid Sussex, Milton Keynes, Newark and Sherwood, Newham, North Hertfordshire, North Norfolk, North Somerset, North Yorkshire, Nottingham, Oadby and Wigston, Oldham, Plymouth, Reading, Reigate and Banstead, Rochdale, Rushcliffe, Rutland, Salford, Sevenoaks, Sheffield, Shropshire, Solihull, South Gloucestershire, Southampton, Southend-on-Sea, Southwark, Spelthorne, Stockport, Surrey Heath, Sutton, Swindon, Tameside, Teignbridge, Tendring, Test Valley, Three Rivers, Thurrock, Tonbridge and Malling, Tower Hamlets, Trafford, Wakefield, Warwick, Watford, West Lancashire, West Oxfordshire, West Suffolk, Westminster, Wigan, Woking, Wolverhampton, Wyre and York
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **DOI:** [10.5281/zenodo.23327502](https://doi.org/10.5281/zenodo.23327502) (every edition; each has a DOI of its own on the Zenodo record)

## Key findings

- 87% of the 166,182 householder applications decided were approved.
- 66% were decided within 8 weeks of validation, the statutory time limit, and 16% on the 56th day itself.
- The 13 councils in London approved 81%, the lowest of any region; in the 7 other regions of 3 or more councils the share ran from 86% to 91%.

## What is in it

| File | Rows | One row is |
| --- | --- | --- |
| [`decisions.csv`](decisions.csv) | 1,009 | a council and a kind of work (or householder work together): decisions, granted, refused, the share approved and days to decide |
| [`refusal-reasons.csv`](refusal-reasons.csv) | 1,089 | a council and a topic: how many of its refusals read gave a reason about it |
| [`decision-days.csv`](decision-days.csv) | 181 | a number of days to decide: how many householder decisions took it |
| [`monthly.csv`](monthly.csv) | 38 | a month (or one of the last two years) of householder work over the councils read the whole window |

Rows with `scope` `councils` are every council together, and `region` one ONS region's councils together. Each file names its `edition`.

## What is deliberately not in it

Counts only. No application reference, address, postcode, coordinates, proposal text, council wording or person's name. Plan Forecast stores no name of an applicant, agent, case officer or objector anywhere.

## `decisions.csv`

| Column | Meaning |
| --- | --- |
| `edition` | The edition, `yyyy-mm` |
| `scope` | `council`, or `councils` for every council together |
| `lpa_name`, `lpa_ons_code` | The local planning authority and its ONS code (empty for `councils`) |
| `proposal_type` | `householder` (the first seven kinds together) or a kind of work (below) |
| `window_start`, `window_end` | The days counted |
| `decisions` | Every decision counted, whatever its outcome |
| `granted`, `refused`, `withdrawn` | By outcome |
| `approved_percent` | Granted of granted and refused, rounded; empty where `held_back` |
| `approved_low_percent`, `approved_high_percent` | Its 95% Wilson interval |
| `timed` | Granted and refused with sound dates: what the days rest on |
| `p25_days`, `median_days`, `p75_days` | Days from validation (or receipt) to decision: each a day some decision took; empty where fewer than 30 were timed |
| `held_back` | `true` where fewer than 30 were granted or refused, so the share approved is empty; `decisions` counts withdrawals too |
| `region` | The council's ONS region (from schema 2); for `scope` `region`, the region the row sums |
| `within_8_weeks` | Of `timed`, decided within 56 days, the statutory time for a householder application (agreed extensions of time are not on the registers) |
| `within_8_weeks_percent`, `within_8_weeks_low_percent`, `within_8_weeks_high_percent` | That share of `timed`, and its 95% Wilson interval |
| `dates_share_percent` | `timed` of granted and refused: the decisions whose register gives usable dates |
| `dates_short` | `true` under 50%: the council's days are flagged and it is not ranked on speed |

Kinds of work:

| `proposal_type` | Meaning |
| --- | --- |
| `rear_extension` | Rear extension |
| `side_extension` | Side extension |
| `two_storey_extension` | Two-storey extension |
| `loft_dormer` | Loft conversion or dormer |
| `outbuilding` | Garden room or outbuilding |
| `garage_conversion` | Garage conversion |
| `porch_front` | Front porch |
| `new_dwelling_garden` | New dwelling in a garden |
| `change_of_use` | Change of use |

## `refusal-reasons.csv`

| Column | Meaning |
| --- | --- |
| `edition`, `scope`, `lpa_name`, `lpa_ons_code`, `window_start`, `window_end` | As above |
| `refusals` | Refusals in the window |
| `refusals_read` | Of those, the refusals whose decision notice was read |
| `topic` | What a reason was about (below) |
| `refusals_citing_topic` | Of the refusals read, how many gave at least one reason about this topic |
| `share_percent` | That, of the refusals read |

A council appears only where at least 30 of its refusals, and half of them, were read. A refusal usually gives several reasons, so the shares add up to more than 100.

| `topic` | Meaning |
| --- | --- |
| `design_character` | Design and character of the area |
| `residential_amenity` | Neighbours' amenity |
| `highway_parking` | Highways and parking |
| `heritage` | Heritage assets |
| `green_belt_open_countryside` | Green Belt and open countryside |
| `trees_landscape_ecology` | Trees, landscape and ecology |
| `flood_drainage` | Flooding and drainage |
| `principle_of_development` | Principle of development |
| `permitted_development` | Not permitted development |
| `living_conditions_future_occupiers` | Living conditions for future occupiers |
| `neighbouring_land_use_conflict` | Conflict with neighbouring land uses |
| `insufficient_information` | Insufficient information |
| `other` | Other |

From schema 2 the refusals are householder refusals, the same applications as `decisions.csv`'s householder rows, so a council's `refusals` equals its householder `refused`. Rows with `scope` `region` are a region's councils read enough to say, the region in `lpa_name`.

## `decision-days.csv`

Householder decisions granted or refused with sound dates, by `days_to_decide` (from validation, or receipt, to decision); `180+` is every decision of 180 days or more. `decisions` sums to the `timed` of the householder row with `scope` `councils`.

## `monthly.csv`

Householder work over the councils read for the whole window (`panel_councils`, the same in every row), so a council added never reads as a trend: one row a month decided (`period` `month`), then `last_12_months` and `previous_12_months`. The columns mean what they do in `decisions.csv`. The latest month may still fill in as registers list decisions late.

## Schema versions

- **1** (October to December 2026): `decisions.csv` and `refusal-reasons.csv`; refusals over the kinds a homeowner's work is classed as.
- **2** (from January 2027): `decisions.csv` gains its last seven columns and `region` rows; refusals are householder refusals; listed building and conservation area consents are counted in neither file; `decision-days.csv` and `monthly.csv` are added. Earlier columns are unchanged and in the same order.

## Updates

A new edition on the first of each month, released here by Plan Forecast's own machine: the files, this README and a GitHub release, from which Zenodo makes a new version of the DOI. Earlier editions stay on the Zenodo record and at their own addresses on the site.

## How to cite

> Plan Forecast (2026). The Plan Forecast Planning Decisions Report, December 2026 edition. https://planforecast.co.uk/research/planning-decisions/2026-12. https://doi.org/10.5281/zenodo.23327502

Attribution, where you reuse the figures:

> Planning decision figures by Plan Forecast (planforecast.co.uk), counted from local planning authorities' own public registers.

## Where else it is published

- **The report:** <https://planforecast.co.uk/research/planning-decisions/2026-12>
- **Zenodo:** <https://doi.org/10.5281/zenodo.23327502>
- **GitHub:** <https://github.com/planforecast/planning-refusal-reasons>
- **Kaggle:** <https://www.kaggle.com/datasets/planforecast/why-english-councils-refuse-planning-permission>
- **Hugging Face:** <https://huggingface.co/datasets/planforecast/planning-refusal-reasons>

## Licence

[Creative Commons Attribution 4.0 International](LICENSE). Copy, publish, adapt and use these figures, including commercially, provided you attribute them. The underlying records remain each authority's own and are published on their registers.

Something wrong, or something that should not be published? [Tell us](https://planforecast.co.uk/takedown).
