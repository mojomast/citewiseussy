# Citewise

Citewise is a local-first Go command-line tool for turning a messy reading backlog into a small, explainable read-next queue. It borrows bibliometric ideas—foundations, overviews, bridges, counterpoints, duplicates, stale hype, citation-style centrality, and prerequisite readiness—without requiring cloud sync, external APIs, scraping, or AI summaries.

## What it does

Citewise reads JSON or CSV backlog files containing reading items and optional relationship edges, then provides four core instruments:

1. **Bibliometric role classifier**: labels items as `foundation`, `overview`, `bridge`, `counterpoint`, `stale-hype`, `duplicate`, or `curiosity-leaf`.
2. **Reading priority scorer**: combines goal fit, graph centrality, prerequisite readiness, freshness/decay, redundancy penalty, and personal energy/time fit.
3. **Queue planner**: creates a short ordered reading plan with rationales and a time budget.
4. **Backlog hygiene analyzer**: reports duplicate clusters, orphan items, stale items, and missing prerequisite bridges.

## Install

From this repository:

```bash
go build -o citewise .
./citewise --help
```

Or install by module path:

```bash
go install github.com/mojomast/citewiseussy@latest
```

## Input format

### JSON

```json
{
  "goal": {
    "prompt": "understand urban tree cooling",
    "topics": ["urban", "trees", "cooling"],
    "familiarity": 2,
    "energy": "medium",
    "time_minutes": 120
  },
  "items": [
    {
      "id": "review",
      "title": "A Review and Primer on Urban Tree Cooling",
      "year": 2023,
      "type": "review",
      "topics": ["urban", "trees", "cooling"],
      "length_minutes": 35,
      "difficulty": 2,
      "goal_fit": 0.95
    },
    {
      "id": "classic",
      "title": "Classic Foundations of Urban Heat Islands",
      "year": 1998,
      "type": "book",
      "topics": ["urban", "climate"],
      "length_minutes": 80,
      "difficulty": 2
    }
  ],
  "edges": [
    {"source_id": "review", "target_id": "classic", "type": "cites"},
    {"source_id": "classic", "target_id": "review", "type": "prerequisite"}
  ]
}
```

### CSV

CSV item rows can use columns such as `id,title,year,type,topics,length_minutes,difficulty,goal_fit`. Edge rows are supported with `record_type=edge,source_id,target_id,edge_type`.

```csv
record_type,id,title,year,type,topics,length_minutes,difficulty,goal_fit,source_id,target_id,edge_type
item,review,A Review and Primer on Urban Tree Cooling,2023,review,urban;trees;cooling,35,2,0.95,,,
item,classic,Classic Foundations of Urban Heat Islands,1998,book,urban;climate,80,2,0.75,,,
edge,,,,,,,,,review,classic,cites
```

## Usage examples

Classify roles:

```bash
./citewise roles --file backlog.json
```

Score the backlog for a current goal:

```bash
./citewise score --file backlog.json --goal "urban trees cooling"
```

Plan a 90-minute queue with at most 3 items:

```bash
./citewise queue --file backlog.json --budget 90 --limit 3
```

Explain a single item:

```bash
./citewise explain --file backlog.json --id review
```

Analyze backlog hygiene:

```bash
./citewise hygiene --file backlog.json
```

Export a Markdown report:

```bash
./citewise export --file backlog.json --budget 120 > reading-report.md
```

JSON output is available for several commands:

```bash
./citewise score --file backlog.json --format json
./citewise hygiene --file backlog.json --format json
```

## Test

```bash
go test ./...
```

## Design notes

- The CLI uses only the Go standard library.
- Scoring is deterministic and inspectable; citation-like centrality is not treated as truth.
- Relationship edge types are normalized for common aliases such as `mentions` → `cites`, `duplicate-of` → `duplicate`, and `responds-to` → `contradicts`.
- The `prerequisite` convention is `source_id` is a prerequisite for `target_id`.
