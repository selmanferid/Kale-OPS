# KALE OPS — Detailed capability catalogue

[Project overview](../README.md#english) · [Türkçe](capabilities-tr.md)

This catalogue reflects project documentation and documented test coverage reviewed on December 13, 2026. Entries are operational capabilities, not separate modules or independently verified maturity scores.

## Documented implemented capabilities

### Production execution

- Draft and planned production records
- Selection of approved or trial formulation version
- Decimal batch quantities and target-weight batch suggestion
- Separate input and output locations
- Material requirements calculated per production record
- Completion records material consumption and output
- Reasoned completion with recorded stock shortage
- Cancellation releases reservations
- Corrections preserve previous values and reverse prior movements

### Formulation lifecycle

- Recipe families and reusable shared recipes
- Multiple recipes for one output
- Stable recipe identity and version history
- Version cloning and comparison of changed materials
- Draft, trial, approved and archived states
- Preferred approved version
- Approval reversal with reason before production use
- Protection of approved or used formulations from edits
- Material selection from canonical stock cards
- Automatic batch weight and supported unit conversion
- Recipe-level and family-level printable technical sheets

### Multi-stage manufacturing

- Intermediate products as formulation inputs
- Producer-recipe discovery for intermediate materials
- Family-specific ordered production routes
- Site-specific applicability of recipe versions
- Route consistency warnings
- Unified family workspace with recipe, quality and rheometer records

### Inventory and reservations

- Opening balance selected from imported stock snapshots
- Independent movement-based stock calculation
- Material reservation without physical consumption at planning stage
- Physical, reserved, held and available quantities in production requirements
- Shortage visibility and other-site stock information
- Recalculation when batch or version changes
- Recorded negative balances when justified
- Append-only stock movement history
- Quality-held trial output excluded from usable stock
- Authorized release of held output

### Material and location master data

- Raw material, intermediate and finished product cards
- Canonical material names and alternate-name mapping
- Alias conflict review and reassignment
- Source-aware material records
- Multi-site and warehouse definitions
- Storage, production and silo location definitions
- Location activation and deactivation
- Search and filtering by material and location

### ERP data exchange and stock visibility

- Spreadsheet import of material lists and stock reports
- Preview and issue resolution before approval
- Repeated-import handling
- Review of ambiguous or unmatched material rows
- Reasoned review of negative values while retaining original information
- Unit normalization for supported units
- Full and partial stock snapshots
- Historical snapshot selection
- Per-row source and report date
- Warnings for incomplete stock coverage and problematic rows

### Internal logistics

- Draft dispatch preparation
- Source-site dispatch and destination-site receipt confirmation
- Pallet and material quantity recording
- Delivery differences with explanations
- Route-based weighing rules
- Dispatch date difference confirmation
- Standard and test document separation
- Reasoned cancellation
- Unique internal document numbering

### Weighbridge and transport documentation

- Vehicle entry and exit weighing
- Measured net load for loading or unloading
- Multiple shipment documents linked to one weighing record
- Multi-stop journey support
- Duplicate or unusual weight review with reason
- Separation of vehicle net load from shipment line quantities
- Internal dispatch document print and PDF
- Reasoned header corrections with revision history
- Reasoned unlinking and cancellation of weighing records

### Quality and technical evidence

- Configurable quality test definitions and limits
- Results linked to recipe versions or production records
- Conforming, nonconforming and pending evaluation states
- Reasoned corrections with historical results
- Rheometer graphs or reports attached as evidence
- Technical sheet integration of quality results and attachments
- Independent authorization for trial-material release

### Digital laboratory

- Shared spreadsheet-style laboratory workspace
- Multi-sample test records
- Automatic result, average and maximum calculations
- Concurrent entry across devices with conflict handling
- Automatic saving and keyboard navigation
- Copy and paste from spreadsheets
- Shift-aware editing and reasoned overrides
- Operator attribution for shared and individual accounts
- Cancellation request and approval or rejection
- Filterable change history
- Selected-data Excel and PDF outputs
- Historical spreadsheet import
- Shift reports distinguishing new tests from updates

### Operational reporting

- Date-range and date-basis shipment reporting
- Site and route-based summaries
- Material-level consolidated totals
- Recorded, provisional and pending weighing distinctions
- Pallet discrepancy summaries
- Separation of draft, cancelled and test shipments
- Filter-consistent spreadsheet exports
- Printable management summary sheets
- Scheduled laboratory shift-report delivery

### Governance and work environment

- Configurable role and permission templates
- Site-scoped data and operation access
- Permission-aware screens and action visibility
- User and account administration
- Read-only access roles
- Critical-operation audit history
- Audit filtering and spreadsheet export
- Role-specific operational shortcuts
- Responsive web interface and installable PWA
- Connection and application-update notifications

## Development objectives

| Area | Objective |
| --- | --- |
| Formulation expansion | Spreadsheet-based recipe import, variation and trial-session workflows, deeper multi-stage chain visualization. |
| Integrated inventory visibility | Complete the shared stock view and connect internal dispatch movements to the independent stock ledger. |
| Material requirements planning | Consolidate material demand across recipes, deduct usable local stock, estimate additional batch needs and propose transfers. |
| ERP reconciliation | Compare independent production and stock records with ERP snapshots; flag missing, duplicate or inconsistent records and consumption differences. |
| Enterprise reporting and alerts | Cross-process reports, configurable tolerances, exception review and consolidated operational alerts. |
| Future integration options | Assess automated read-only ERP synchronization if access becomes available; evaluate deeper field-device workflows. |

Scope boundaries: ERP exchange is file-based with no direct write-back. Internal documents are not statutory electronic dispatch documents. Planned features are not presented as released. Real records, source code, security configuration and internal implementation details are not published.
