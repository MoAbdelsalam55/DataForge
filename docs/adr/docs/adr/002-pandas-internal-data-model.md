# ADR-002: Use Pandas DataFrame as the Initial Internal Data Model

- **Status:** Accepted
- **Date:** 2026-12-26

## Context

DataForge is designed to work with multiple data sources, including CSV files, Excel files, SQLite, and PostgreSQL databases.

Each source has its own format and access method. Allowing the Core Engine to handle every source type directly would increase complexity and coupling.

A unified internal data representation is needed to ensure consistent data processing across different sources.

## Decision

DataForge will use Pandas DataFrame as its initial internal data model.

All supported data sources will be converted into Pandas DataFrames before entering the Core Engine.

The Core Engine will operate on DataFrames without depending on the original data source.

## Alternatives Considered

- **Pandas DataFrame:** Provides a mature and feature-rich data structure for tabular data processing.
- **Python Lists and Dictionaries:** Native and lightweight, but require implementing many data manipulation operations manually.
- **Custom Internal Data Model:** Offers greater control but introduces unnecessary development complexity at this stage.

## Rationale

Pandas DataFrame was selected because it:

- Provides consistent tabular data representation.
- Supports efficient data manipulation and transformation.
- Includes built-in operations for cleaning, filtering, grouping, and aggregation.
- Integrates naturally with NumPy and the Python data ecosystem.
- Allows the Core Engine to remain independent of individual data sources.

## Consequences

**Positive:**

- Unified data representation across supported sources.
- Simpler Core Engine implementation.
- Reusability of data processing operations.
- Access to the Pandas ecosystem.

**Trade-offs:**

- DataFrames generally require loading data into memory.
- Very large datasets may exceed available memory.
- Some source-specific information may require separate metadata handling.

## Future Considerations

Chunking, streaming, and alternative processing engines may be introduced when dataset size or performance requirements justify them.

These additions should not compromise the independence of the Core Engine from individual data sources.
