# KiraF — high-level architecture

KiraF is a modular system for collecting, normalizing, storing, and distributing real-estate listing information.

## Main capabilities

- Listing ingestion from supported external platforms.
- Address, street, and listing-characteristic normalization.
- Image and media processing.
- Database-backed processing history and workflow state.
- Integration with messaging and social platforms.
- Background processing for tasks that should not block user-facing flows.

## Design principles

1. **Separate source adapters from shared business logic.** Platform-specific parsing should not duplicate normalization and formatting rules.
2. **Keep durable state in the database.** Processing state and history should be recoverable and auditable.
3. **Isolate external side effects.** Real publishing, messaging, and production operations must be explicitly controlled.
4. **Keep credentials out of source control.** Runtime configuration belongs in environment-specific secret storage.
5. **Preserve operational boundaries.** Development, staging, and production environments must not share browser profiles or credentials.

## Scope of this public repository

This repository is intentionally incomplete. It publishes selected reusable logic and a high-level overview, not internal deployment topology, private datasets, live endpoints, operational identifiers, or the full production system.

The private development repository remains the source of truth.
