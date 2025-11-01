## Summary

This PR introduces two smart contracts that enable users to build cohesive personal narratives from scattered digital artifacts. The system provides blockchain-based infrastructure for linking memories, maintaining citation integrity, and optimizing narrative coherence.

## Changes

### New Contracts

#### `memory-de-duplication-index.clar` (273 lines)
Links digital artifacts (commits, photos, notes) into canonical life-events with citations:

- **Event Management**: Create and manage canonical life events with titles, descriptions, categories, and timestamps
- **Artifact Registration**: Register digital artifacts with content hashing to prevent duplicates
- **Linking System**: Connect artifacts to events while maintaining ownership and authorization
- **Citation Tracking**: Add source citations to artifacts for traceability
- **De-duplication**: Content-based hash indexing prevents duplicate artifact storage

**Key Functions:**
- `create-event`: Creates canonical life events
- `register-artifact`: Registers artifacts with duplicate detection
- `link-artifact-to-event`: Establishes artifact-event relationships
- `add-citation`: Adds source citations to artifacts
- `update-event-description` / `update-event-status`: Event modification functions

#### `arc-coherence-optimizer.clar` (330 lines)
Suggests narrative moves that maintain story coherence:

- **Narrative Arcs**: Define and track personal narrative arcs with target themes
- **Suggestion Engine**: Generate and track suggestions for maintaining narrative coherence
- **Coherence Scoring**: Dynamic coherence score calculation (0-100 scale)
- **Theme Management**: Add thematic elements with weighted importance
- **Impact Tracking**: Monitor the effect of applied suggestions on narrative quality

**Key Functions:**
- `create-narrative`: Initializes narrative arcs with themes
- `add-suggestion`: Creates coherence-maintaining suggestions
- `apply-suggestion`: Applies suggestions and updates coherence scores
- `add-theme`: Adds weighted thematic elements
- `update-coherence-score` / `update-target-theme`: Narrative tuning functions

## Technical Details

### Data Structures

**Events**: Timestamped canonical life moments with metadata
**Artifacts**: Content-addressed digital objects with ownership
**Citations**: Source attribution for artifacts
**Narratives**: User-defined story arcs with coherence metrics
**Suggestions**: Actionable recommendations with priority and impact scores
**Themes**: Weighted narrative elements for consistency checking

### Security Features

- Principal-based ownership for all entities
- Authorization checks on all modification operations
- Content-based de-duplication prevents storage bloat
- Immutable linking ensures data integrity

### Architecture

The contracts operate independently without cross-contract calls or trait usage, maintaining simplicity and gas efficiency. Each contract manages its own state through well-defined data maps and provides comprehensive read-only functions for querying.

## Testing

Both contracts pass syntax validation via `clarinet check` with only informational warnings about potentially unchecked data (standard for string/utf8 inputs).

## Future Enhancements

- Event deletion and unlinking capabilities
- Batch operations for artifact registration
- Advanced coherence algorithms based on ML models
- Cross-contract integration for enhanced functionality
