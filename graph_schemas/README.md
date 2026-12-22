# Full graph schemas: SPOKE, SPOKEdev, SPOKEtest

A one-time snapshot of the full Neo4j schema of each of the three SPOKE graphs. Each
file lists every node and edge type, with its instance count, its properties and their
stored types, and (for node types) the relationships it takes part in.

These are point-in-time snapshots. They are not refreshed automatically. The scan date
of each graph is in its .meta.json file.

- **SPOKE** (production): spoke_prod.json, metadata in spoke_prod.meta.json
- **SPOKEdev** (development): spokedev.json, metadata in spokedev.meta.json
- **SPOKEtest** (spokeNeo / spoke-forge target): spoketest.json, metadata in spoketest.meta.json

## Fetching programmatically

Each file is a plain HTTPS fetch of the raw file:

```
https://raw.githubusercontent.com/BaranziniLab/spoke-public-docs/main/graph_schemas/spoke_prod.json
https://raw.githubusercontent.com/BaranziniLab/spoke-public-docs/main/graph_schemas/spokedev.json
https://raw.githubusercontent.com/BaranziniLab/spoke-public-docs/main/graph_schemas/spoketest.json
```

## File format

Each schema file is one JSON object keyed by the exact type name. It has the same
shape as the spoke-forge schema cache. An abridged example:

```json
{
  "Gene": {
    "type": "node",
    "count": 12345,
    "properties": { "identifier": { "indexed": true, "type": "Long" } },
    "relationships": {
      "ENCODES_GeP": { "direction": "out", "labels": ["Protein"] }
    }
  },
  "ENCODES_GeP": {
    "type": "relationship",
    "count": 6789,
    "properties": { "sources": { "indexed": false, "type": "StringArray" } }
  }
}
```

- type: node or relationship.
- count: number of instances, as reported by APOC.
- properties: property name, its stored Neo4j type and, where known, whether it is
  indexed.
- relationships (node types only): each edge type the node takes part in, its
  direction relative to this node, and the node labels at the other end.

## How it was made

Each graph was scanned read-only in two passes, the same method spoke-forge uses:

1. apoc.meta.schema() for the structure: types, counts, relationship topology and
   indexed flags. APOC samples, so it can miss sparse properties.
2. db.schema.nodeTypeProperties() and db.schema.relTypeProperties() for an
   exhaustive property list. Where the two disagree on a property type, the
   exhaustive pass wins.
