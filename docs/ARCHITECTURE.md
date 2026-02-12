# Architecture Guide

This document outlines the high-level architecture patterns used in this workspace.

## Layered Architecture

Projects in this workspace typically follow a layered approach:

### Layer 1: Input/Interface
- CLI commands (with argument parsing)
- REST API endpoints
- Browser bookmarklets
- File watchers/event listeners

### Layer 2: Business Logic
- Core processing and transformations
- Data validation
- Service classes

### Layer 3: Data/Persistence
- Database models (ORM)
- File I/O operations
- External API calls

### Layer 4: Utilities & Support
- Configuration management
- Logging and monitoring
- Shared helpers

## Module Design Principles

1. **Single Responsibility**: Each module has one reason to change
2. **Dependency Injection**: Pass dependencies explicitly
3. **Composition over Inheritance**: Prefer interfaces/protocols to class hierarchies
4. **Minimize Side Effects**: Keep functions pure when possible
5. **Explicit over Implicit**: Clear intent beats clever code

## Testing Strategy

- **Unit tests**: Fast, isolated, no external dependencies
- **Integration tests**: Test module interactions
- **End-to-end tests**: Full workflow testing (use sparingly)
- Coverage target: Aim for 70%+ on critical paths

## Performance Considerations

- Profile before optimizing
- Cache expensive computations
- Use appropriate data structures (dict for O(1) lookups, etc.)
- Consider memory usage for large datasets
- Async I/O for concurrent operations

## Error Handling

- Fail fast at validation boundaries
- Log with context (what data caused the error?)
- Provide meaningful error messages to users
- Distinguish between user errors and system errors
