<p align="center"><img src="assets/banner.svg" width="100%" alt="Albania: 187 API endpoints for AI agents. agentpopulation.com."></p>

# Albania API endpoints

**187 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Albania_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 187 rows; the `part` files hold all 187.

Selection rule: rows where `country` is `AL` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-30 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Albania_API_Endpoints_AgentPopulation_part01.csv.gz` | 187 |
| `data/Albania_API_Endpoints_AgentPopulation_Sample.csv` | 187 |
| `data/Albania_API_Services_AgentPopulation.csv` | 2 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization E9FE1JuiACmTPbPv | services7.arcgis.com | 169 |
| opendata.gov.al | opendata.gov.al | 18 |

## Examples

- [Thesari](https://opendata.gov.al/api/Treasure/2025-10-17/json) · opendata.gov.al · 2026-12-16
- [administrativeunit em unemplm 2001 view (layer 0)](https://services7.arcgis.com/E9FE1JuiACmTPbPv/arcgis/rest/services/administrativeunit_em_unemplm_2001_view/FeatureServer/0/query?where=1%3D1&outFields=%2A&resultRecordCount=5&f=json) · ArcGIS organization E9FE1JuiACmTPbPv · 2026-12-30
- [administrativeunit p nomarrf 2001 view (layer 0)](https://services7.arcgis.com/E9FE1JuiACmTPbPv/arcgis/rest/services/administrativeunit_p_nomarrf_2001_view/FeatureServer/0/query?where=1%3D1&outFields=%2A&resultRecordCount=5&f=json) · ArcGIS organization E9FE1JuiACmTPbPv · 2026-12-30
- [municipality m footcycl 2011 view (layer 0)](https://services7.arcgis.com/E9FE1JuiACmTPbPv/arcgis/rest/services/municipality_m_footcycl_2011_view/FeatureServer/0/query?where=1%3D1&outFields=%2A&resultRecordCount=5&f=json) · ArcGIS organization E9FE1JuiACmTPbPv · 2026-12-30
- [prefecture hh compute 2001 view (layer 0)](https://services7.arcgis.com/E9FE1JuiACmTPbPv/arcgis/rest/services/prefecture_hh_compute_2001_view/FeatureServer/0/query?where=1%3D1&outFields=%2A&resultRecordCount=5&f=json) · ArcGIS organization E9FE1JuiACmTPbPv · 2026-12-30

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 176, csv 7, xml 4.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
