# PureStorage MDM Prototypes

Rapid master-data-management prototypes for a storage device company.

## Live demo

**[Asset MDM Console →](https://gradioai.github.io/purestorage-mdm-prototype/)**

An interactive asset hierarchy console (Organization → Data Center → Cluster → Array → Component), with domain switching (Storage Arrays / Network Fabric / Host Connectors / Cloud Volumes), a Match & Merge conflict-resolution workflow, a Financial View (CapEx/depreciation/support renewals plus subscription reserves, lease schedules, and Evergreen//One commercial terms), a Facility & Power panel on two Array Clusters (PDU feeds, rack/cage coordinates, real-time draw, PUE/WUE, power-anomaly flagging), and an audit log. All data is embedded sample data — no backend.

Two data domains are included only as minimal (1–2 node) samples to flag that they've been considered in the model, not fully built out: **Spatial/Power** (cluster-level facility data) and the **Subscriptions & Commercial Contracts** layer within Financial View.

## Product MDM schema + sample data

- [`schema/product_item.schema.json`](schema/product_item.schema.json) — JSON Schema for a Product golden record (specs, classification, source-system crosswalk, governance/survivorship)
- [`schema/product_hierarchy.schema.json`](schema/product_hierarchy.schema.json) — ProductFamily / ProductModel reference entities
- [`data/`](data/) — sample golden records and hierarchy reference data validating against the schemas above
