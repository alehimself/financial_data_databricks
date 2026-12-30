# Decision log
## D-001: Medallion layers as separate schemas
- Date: 2026-12-22
- Context: I need to separate raw, cleaned and business-ready data.
- Options: one schema with table prefixes; one schema per layer; one catalog per layer.
- Decision: one schema per layer (raw, bronze, silver, gold) in catalog `lakeside`.
- Why: permissions can be granted per layer (analysts get gold only), and names stay short.
- Consequences: cross-layer queries use three-level names.