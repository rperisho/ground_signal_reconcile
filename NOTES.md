# Inventory Snapshot Reconciliation – Notes

## Approach

The reconciliation process compares two inventory snapshots using 'sku' as the unique identifier. An outer join is performed on the SKU column to ensure all records from both snapshots are retained. This allows clear identification of:

* New items (present only in the latest snapshot)
* Removed items (present only in the previous snapshot)
* Quantity changes (items present in both snapshots with differing quantities)
* A 'quantity change' column is calculated to quantify inventory differences between snapshots.

## Assumptions \& Design Decisions

* "sku" uniquely identifies each product.
* Quantity values should never be negative.
* Duplicate SKUs represent data quality issues.
* Missing SKUs are invalid and flagged during validation.
* Snapshot files contain consistent column names.

## Data Quality Checks

Before reconciliation, the following validations are performed:

* Missing required columns
* Duplicate SKUs
* Negative quantities
* Missing SKU values

These checks help ensure reconciliation results are reliable.

## Testing Strategy

Testing was performed in Jupyter Notebook using small in-memory DataFrames. Core scenarios tested include:

* Detection of new items
* Detection of removed items
* Detection of quantity changes
* No-change scenario
* Validation rule enforcement

Future enhancements could include command-line argument support, structured logging, expanded test coverage, and additional schema validation.

