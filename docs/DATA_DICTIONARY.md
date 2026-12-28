# Data dictionary

## Graph document

`data/graph.json` is the canonical graph snapshot. Its top-level fields identify the schema and edition, explain provenance and licensing, and contain `nodes` and `edges` arrays.

### Nodes

Every node has a stable namespaced `id`, a `type`, and a human-readable `name`. Addressable entities such as companies, sectors, workflows, products, categories, and decisions also have a canonical `url`; taxonomy-only nodes may not. Most nodes include a slug and editorial description. Entity types in the current schema are:

- `company`
- `sector`
- `capability`
- `market`
- `region`
- `value_chain_stage`
- `workflow`
- `software_product`
- `category`
- `market_data_requirement`
- `decision`

Company nodes carry source-review fields such as `sources`, `lastReviewed`, `datePublished`, and `lastMateriallyUpdated`. Additional fields vary by type and are preserved in the snapshot.

### Edges

An edge is a directed relationship with three required strings:

```json
{
  "from": "company:eog-resources",
  "to": "sector:exploration-production",
  "relationship": "has_primary_sector"
}
```

Both endpoint IDs must exist in `nodes`. Relationship types include company classifications (`has_primary_sector`, `operates_in_sector`, `has_capability`, `serves_market`, `operates_in_region`, `participates_in_value_chain_stage`, and `participates_in_workflow`) and software/data-decision relationships (`offers_software_product`, `belongs_to_category`, `evaluated_through_workflow`, `requires_market_data`, `informs_decision`, and `supports_decision`).

## Company table

`data/companies.csv` provides one row per company, core profiles first. Multi-value fields use `; ` as the delimiter.

| Column | Meaning |
|---|---|
| `slug` | Stable company identifier; matches the `slug` of the company node in `graph.json`. |
| `name` | Company name. |
| `domain`, `website` | The company's own public website. These point to third-party sources. |
| `btugraph_url` | Canonical BTU Graph profile. |
| `primary_sector` | Sector identifier; matches a `sector` node. |
| `company_type` | Editorial classification of the company's role. |
| `tagline` | One-sentence BTU Graph description. |
| `markets`, `regions`, `value_chain_stages` | Editorial classifications, as display names. |
| `capability_ids` | Canonical capability identifiers; match `capability` nodes. |
| `indexable` | `true` for a core energy profile; `false` for an energy-adjacent profile kept out of sector listings. |
| `sec_ticker` | Stock ticker for a US-listed company; otherwise empty. |
| `hq_location` | Headquarters when a public source states it; otherwise empty. |
| `last_reviewed`, `last_materially_updated` | Review and change dates. |

Evidence links are in `graph.json`, in each company node's `sources`.

Dates use ISO 8601 `YYYY-MM-DD`. CSV consumers must support quoted fields because values may contain commas.

## Stability

Node IDs are the stable join key. Display labels and descriptions can change as evidence or taxonomy improves. Consumers should pin a tagged release for reproducible work and use the edition and schema version to detect changes.
