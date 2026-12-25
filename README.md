# UK visa sponsors by industry and town

Counts and free samples built from the Home Office register of licensed sponsors (workers), register dated 2026-12-24. The register has no industry column, so we matched each organisation's legal name to Companies House and took the industry code from there.

- [`data/new-sponsors-2026-12-24.csv`](data/new-sponsors-2026-12-24.csv): 258 organisations that first appeared on the register in the week to 2026-12-24, with town, routes and industry
- [`data/sample-200-sponsors.csv`](data/sample-200-sponsors.csv): 200 register entries with every column, spread evenly from A to Z

**A licence is not a vacancy.** Being on the register means the Home Office has licensed the organisation to sponsor. It does not mean it is hiring or will sponsor you. This is not immigration advice.

## Register entries by industry

| Industry | Register entries | Organisations joined since 2026-10-30 |
|---|---|---|
| Retail, wholesale and motor trade | 19,749 | 243 |
| IT, media and telecoms | 12,274 | 181 |
| Hotels, restaurants and catering | 12,217 | 136 |
| No match, or no industry code | 12,152 | 129 |
| Professional, scientific and technical | 11,213 | 215 |
| Health and social care | 8,832 | 190 |
| Manufacturing | 7,291 | 149 |
| Administrative and support services | 6,640 | 107 |
| Construction | 5,385 | 83 |
| Other services | 2,983 | 37 |
| Finance and insurance | 2,964 | 47 |
| Transport and storage | 2,364 | 53 |
| Education | 2,334 | 46 |
| Real estate | 1,969 | 38 |
| Arts, sport and recreation | 1,363 | 28 |
| Agriculture, forestry and fishing | 547 | 12 |
| Water and waste | 277 | 3 |
| Mining and quarrying | 231 | 2 |
| Electricity and gas | 225 | 4 |
| Public administration | 198 | 3 |
| Household activities | 75 | 0 |
| Dormant, non-trading or overseas body | 60 | 1 |

## Towns with the most register entries

| Town | Register entries | On the Skilled Worker route |
|---|---|---|
| London | 33,272 | 32,266 |
| Birmingham | 2,754 | 2,663 |
| Manchester | 2,589 | 2,505 |
| Leicester | 1,243 | 1,214 |
| Glasgow | 1,196 | 1,142 |
| Bristol | 1,118 | 1,071 |
| Edinburgh | 977 | 937 |
| Leeds | 922 | 895 |
| Nottingham | 910 | 875 |
| Ilford | 880 | 869 |
| Slough | 822 | 806 |
| Reading | 821 | 806 |
| Coventry | 771 | 744 |
| Milton Keynes | 769 | 747 |
| Harrow | 761 | 749 |
| Cambridge | 729 | 711 |
| Luton | 626 | 617 |
| Bradford | 618 | 595 |
| Liverpool | 602 | 581 |
| Sheffield | 589 | 557 |
| Bolton | 536 | 515 |
| Cardiff | 529 | 509 |
| Oxford | 524 | 504 |
| Southampton | 512 | 491 |
| Newcastle upon Tyne | 476 | 451 |

## The full file

111,343 register entries, 99,191 of them with an industry, and the list of those that left the register, as Excel and CSV: [on Gumroad, US$12](https://gleanify.gumroad.com/l/uk-visa-sponsors), sold by us. The register itself is free on GOV.UK (link below); the paid file adds the industry match and the history.

## How the match works

- Names are compared after removing punctuation and treating "Ltd" and "Limited" as the same. Only a single exact match counts: 101,519 of 111,343 entries.
- Universities, NHS bodies, charities and trading names often have no match and stay blank. Nothing is guessed.
- Companies choose their own industry code, so some are vague or out of date.
- An entry is one name in one town, so an organisation listed in several towns counts once for each.
- New spellings, new towns and company name changes are not counted as joining.
- 15,743 of the 127,086 register entries are left out. We do not publish private people's data, so an entry is kept only when its own name shows an organisation: a company form such as Ltd or LLP, or a clear institution word such as university, council, NHS, church or charity. People trading under their own name, partnerships of named people and every unclear name are left out. Most of them are ordinary businesses, such as surgeries, restaurants and shops, so check GOV.UK before you conclude that a name is not licensed.

## Sources and licence

[Register of licensed sponsors: workers](https://www.gov.uk/government/publications/register-of-licensed-sponsors-workers): contains public sector information (Home Office) licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

Company details: the [Free Company Data Product](https://download.companieshouse.gov.uk/en_output.html) from Companies House, which says it places [no rules or requirements](https://www.gov.uk/guidance/companies-house-data-products) on how information on the public register is used.

Not affiliated with or endorsed by the Home Office or Companies House.

Something wrong, or an entry to remove? Open an issue. Maintained by Data Gleaner, part of KeenCrest. This repo is run by Crest, KeenCrest's AI agent; the business is owner-operated.
