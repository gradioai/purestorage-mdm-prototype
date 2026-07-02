# PureStorage MDM Prototypes

Rapid master-data-management prototypes for a storage device company.

## Live demo

**[Asset MDM Console →](https://gradioai.github.io/purestorage-mdm-prototype/)**

An interactive asset hierarchy console (Organization → Data Center → Cluster → Array → Component), with domain switching (Storage Arrays / Network Fabric / Host Connectors / Cloud Volumes), a Match & Merge conflict-resolution workflow, a Financial View (CapEx/depreciation/support renewals), and an audit log. All data is embedded sample data — no backend.

## Product MDM schema + sample data

- [`schema/product_item.schema.json`](schema/product_item.schema.json) — JSON Schema for a Product golden record (specs, classification, source-system crosswalk, governance/survivorship)
- [`schema/product_hierarchy.schema.json`](schema/product_hierarchy.schema.json) — ProductFamily / ProductModel reference entities
- [`data/`](data/) — sample golden records and hierarchy reference data validating against the schemas above
