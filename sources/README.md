# Input data and study sites

The links below point to the original providers. Consult each provider for attribution and reuse terms. The source collections contain more observations than the samples used in the study.

| Study area | Source | Selection documented for GeoStop |
| --- | --- | --- |
| Brittany, 2017 | [BreizhCrops on Zenodo](https://zenodo.org/records/14585341) and the [BreizhCrops distribution](https://github.com/dl4sits/BreizhCrops) | Four regions, FRH01–FRH04. The study drew 25,000 parcels per region before removing sunflower and nuts. See [Level-2A archive names, sizes and provider checksums](breizhcrops.csv). |
| United States, 2019–2021 | [Sentinel-2 Level-2A](https://planetarycomputer.microsoft.com/dataset/sentinel-2-l2a) and [USDA Cropland Data Layers](https://planetarycomputer.microsoft.com/dataset/usda-cdl) | Seven sites, 4,000 pixels per site and year. Each window spans 10 km by 10 km. The study used a 20 m grid, homogeneous 3 × 3 CDL neighbourhoods, confidence of at least 80% and an 80 m sampling lattice. |
| France, 2018–2021 | [IGN Registre parcellaire graphique](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_RPG), [IGN ADMIN EXPRESS](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_ADMIN-EXPRESS) and [Sentinel-2 Level-2A](https://planetarycomputer.microsoft.com/dataset/sentinel-2-l2a) | The Brittany source used the same 20 windows in 2018 and 2019. Each of the four blind targets used six windows. The parcel filter required at least 0.5 ha and one 20 m pixel after a 10 m inward buffer. |

## Sampling metadata

[US site-years](../data/us_site_years.csv) lists the study window centres in decimal degrees and acquisition counts by year. The site centres were read from the original extraction and fold scripts. Counts come from the dataset export. Coordinates identify study windows only. The file does not contain sampled pixel locations.

[Class mapping](../data/class_mapping.csv) records the US CDL codes, the retained BreizhCrops class IDs and the French RPG codes. Each dataset has its own zero-based class index. In the RPG mapping, `OTHER` covers every unlisted code. The US and BreizhCrops mappings come from the early analysis scripts, and the RPG mapping follows the supplementary protocol.

The study formed 10-day median composites from ten Sentinel-2 bands and carried the last valid observation forward when needed. France used the calendar year. US observations ran from 1 April to 31 October. The acquisition counts and observation medians describe different quantities. The former count images at a site and the latter count valid observations per sampled unit.
