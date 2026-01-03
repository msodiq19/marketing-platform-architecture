# Marketing Automation Platform - Architecture Case Study

> A demonstration of maintainable React architecture through clear domain boundaries, documented decisions, and testable design.

## Overview

This repository contains architectural documentation for a production-grade marketing automation platform. Rather than showcasing features, this demonstrates **system thinking** through:

- **Layered architecture** with enforced boundaries
- **Architecture Decision Records (ADRs)** documenting key choices
- **Testing philosophy** focused on behavior over implementation
- **Permission system** as a first-class architectural concern

## What's Inside

### 📄 [CASE_STUDY.md](./CASE_STUDY.md)

Comprehensive analysis (12,000 words) of architectural decisions, domain modeling, and tradeoffs. Covers:

- Service layer separation from React components
- SWR for state management over Redux
- Permission-based access control design
- Testing strategy (integration over unit)
- What the project intentionally does NOT do

### 📁 [ADR/](./ADR)

Architecture Decision Records documenting major technical choices:

- **ADR-001**: Service Layer Separation
- **ADR-002**: SWR Over Redux
- **ADR-003**: No Client-Side Token Refresh
- **ADR-004**: Permission System Design
- **ADR-005**: Integration Testing Strategy

### 📋 [QUICK_REFERENCE.md](./QUICK_REFERENCE.md)

Portfolio strategy and application guidance

## Core Architectural Principles

### 1. Layered Architecture

```
UI Components (pages/, components/)
  ↓
Custom Hooks (hooks/)
  ↓
Services (services/)
  ↓
Infrastructure (lib/axios)
```

**Rules**:

- Components NEVER import axios
- Services NEVER import React
- No upward dependencies
- Types flow downward

### 2. Domain Model

The platform manages these core concepts:

- **Campaign**: Targeted communication initiatives
- **Agent**: Autonomous conversational entities
- **Prompt**: Reusable message templates
- **Customer**: End-users with conversation history
- **Organization**: Multi-tenant boundary with RBAC

### 3. Permission System

```typescript
const canCreate = hasPermission("campaigns", "create");
const canDelete = hasPermission("campaigns", "delete");

{
  canCreate && <Button>New Campaign</Button>;
}
{
  canDelete && <DeleteButton />;
}
```

Authorization checks are explicit, not hidden in HOCs or middleware.

### 4. Testing Strategy

- **70%** Integration tests (full component trees with mocked services)
- **30%** Unit tests (pure utility functions)
- **0%** Snapshot tests (breaks on CSS changes)
- **0%** E2E tests (deferred until API stabilizes)

## Key Results

| Metric                  | Value                                        |
| ----------------------- | -------------------------------------------- |
| Code reduction vs Redux | 85% less boilerplate                         |
| Test coverage           | ~60% (focused on critical paths)             |
| Permission-related bugs | 0 (in 6 months)                              |
| Refactor test breakage  | 0 (tests prove behavior, not implementation) |

## Why This Matters

This documentation demonstrates:

✅ **Clear thinking** - Every decision documented with alternatives considered  
✅ **Tradeoff awareness** - Explicit pros/cons, no silver bullets  
✅ **Change tolerance** - Backend API changes affect isolated service files  
✅ **Team scalability** - New developers onboard in hours, not days

## What This Is NOT

- ❌ A startup or product
- ❌ A tutorial or framework guide
- ❌ Generic "best practices" advice
- ❌ Feature showcase

This is an **engineering judgment showcase** through documented architectural decisions.

## Project Stats

- **Domain Services**: 15
- **Custom Hooks**: 18
- **Pages**: 15
- **Reusable Components**: 40+
- **Integration Tests**: 47
- **ADRs**: 5

**But numbers don't matter. Structure does.**

## Reading Guide

**For hiring managers** (15 minutes):

1. Read [CASE_STUDY.md](./CASE_STUDY.md) sections 1-2 (Problem Domain, Architectural Decisions)
2. Skim [ADR-001](./ADR/001-service-layer-separation.md) and [ADR-002](./ADR/002-swr-over-redux.md)
3. Review "Testing Philosophy" section

**For engineers** (45 minutes):

1. Read full [CASE_STUDY.md](./CASE_STUDY.md)
2. Read all [ADRs](./ADR/)
3. Review code examples in ADRs

**For architects** (2 hours):

1. Read everything
2. Check "Compliance" sections in ADRs
3. Review "When to revisit" criteria

## Related Resources

- [Blog Post: "What I Stopped Doing in React Projects"](./BLOG_POST.md) - 5 practices I eliminated and why code got better

## License

MIT License - See [LICENSE](./LICENSE) file for details.

This documentation is free to use as a reference for your own architectural documentation.

## Author

**Sodiq Muhammed**

- GitHub: [@msodiq19](https://github.com/msodiq19)
- Portfolio: [github.com/msodiq19/marketing-platform-architecture](https://github.com/msodiq19/marketing-platform-architecture)

---

**Last Updated**: January 2026

For questions about architectural decisions or implementation details, open an issue on [GitHub](https://github.com/msodiq19/marketing-platform-architecture).
