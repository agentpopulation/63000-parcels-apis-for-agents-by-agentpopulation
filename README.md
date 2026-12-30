<p align="center"><img src="assets/banner.svg" width="100%" alt="Land parcels: 63,446 API endpoints for AI agents. agentpopulation.com."></p>

# Land parcels API endpoints

**63,446 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 8,763 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Land_parcels_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 63,446.

Selection rule: rows whose title contains one of these words: `parcel, parcels, cadastre, cadastral, catastro, kataster, lots`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Land_parcels_API_Endpoints_AgentPopulation_part01.csv.gz` | 63,446 |
| `data/Land_parcels_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Land_parcels_API_Services_AgentPopulation.csv` | 8,763 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| UC Davis Continuing and Professional Education (ArcGIS Online) | services7.arcgis.com | 2,731 |
| ArcGIS organization vQ3OYhyPnynK3Zqb | services3.arcgis.com | 397 |
| ArcGIS Urban Team (ArcGIS Online) | services8.arcgis.com | 394 |
| cteco-web1.grove.ad.uconn.edu | cteco-web1.grove.ad.uconn.edu | 338 |
| giswww.westchestergov.com | giswww.westchestergov.com | 280 |
| analisi.transparenciacatalunya.cat | analisi.transparenciacatalunya.cat | 258 |
| CREC (ArcGIS Online) | services7.arcgis.com | 241 |
| maps.co.monterey.ca.us | maps.co.monterey.ca.us | 217 |
| The Nature Conservancy (ArcGIS Online) | services.arcgis.com | 205 |
| ArcGIS Urban Dev (ArcGIS Online) | services9.arcgis.com | 205 |

## Examples

- [Parcels\_data](https://siouxfalls.data.socrata.com/resource/e9df-5w2g.json?$limit=5) · siouxfalls.data.socrata.com · 2026-12-16
- [Parcels](https://services5.arcgis.com/m528W8U8YDYeMPrQ/arcgis/rest/services/Basemap/FeatureServer/15/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Clayton County GIS (ArcGIS Online) · 2026-12-19
- [Parcels](https://services2.arcgis.com/cFEFS0EWrhfDeVw9/arcgis/rest/services/urban_database_view_6eb18959-062e-42ca-bf52-9b54e8b8c324/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri R&D Center Zurich (ArcGIS Online) · 2026-12-20
- [LOTS TRAIL](https://services1.arcgis.com/vY6WuhLW0HkFe6Fl/arcgis/rest/services/Snowmobile_lots_20220916_%281%29LINESLAYER/FeatureServer/64/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri Canada - National Capital Region (ArcGIS Online) · 2026-12-23
- [Idaho/IPC\_Alternatives\_a / Parcels By ROE Status](https://maps3.hdrgateway.com/arcgis/rest/services/Idaho/IPC_Alternatives_a/MapServer/49/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · maps3.hdrgateway.com · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 62,694, geojson 327, xml 313, csv 112.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
