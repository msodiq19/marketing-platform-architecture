# AI Agent Instructions: Marketing Platform Documentation

## Project Overview

This is a **documentation-first portfolio repository** containing architectural analysis for a production React marketing automation platform built for a client. This repository currently contains NO executable code—it's technical writing demonstrating system thinking and architectural decision-making from real-world implementation.

**Current Status**: Documentation phase (CASE_STUDY.md, ADRs completed). Public code implementation optional depending on portfolio strategy.

## Repository Purpose

**Primary Goal**: Demonstrate engineering judgment through documented architectural decisions. Code implementation is secondary—many senior roles value written analysis over live demos.

**Key Files**:

- `CASE_STUDY.md` - Comprehensive architecture analysis of the marketing platform (12,000 words)
- `ADR/` - Architecture Decision Records documenting key technical choices
- `README.md` - Public-facing repository landing page

**Internal Files** (not in public repo, for local development only):

- `SANITIZATION_GUIDE.md` - Strategy for converting private client work (gitignored)
- `README_DEMO_TEMPLATE.md` - Template reference (gitignored)
- `QUICK_REFERENCE.md` - Portfolio strategy notes (gitignored)
- `BLOG_POST.md` - Draft for external publication (gitignored)

## Core Architectural Concepts (from CASE_STUDY.md)

### Layered Architecture Pattern

The documented system follows strict layered separation:

```
UI Components (pages/, components/)
  → Custom Hooks (hooks/)
    → Services (services/)
      → Infrastructure (lib/axios)
```

**Critical Rules**:

- Components NEVER import axios directly
- Services NEVER import React
- Hooks coordinate state, don't contain business logic
- No upward dependencies, no circular dependencies

### Domain Model

The platform manages these core concepts:

- **Agent**: Autonomous conversational entities
- **Campaign**: Targeted communication initiatives
- **Prompt**: Reusable message templates
- **Organization**: Multi-tenant boundary with RBAC
- **Customer**: End-users with conversation history

These are domain concepts, not UI concepts—they exist independent of React.

## Key Architectural Decisions

### 1. Service Layer Separation (ADR-001)

**Pattern**: All HTTP communication isolated in `/services` folder.

**Service Structure**:

```typescript
// services/campaignService.ts
export interface PaginatedCampaignsResponse {
  info: Campaign[];
  currentPage: number;
  totalPages: number;
}

export async function getCampaigns(page = 1, limit = 10): Promise<PaginatedCampaignsResponse> {
  const resp = await api.get(`${BASE}?page=${page}&limit=${limit}`);
  // Normalize backend response
  return { info: data.info ?? [], currentPage: data.currentPage ?? 1, ... };
}
```

**Why**: Backend API changes affect one file per domain, not 50+ components.

### 2. SWR Over Redux (ADR-002)

**Pattern**: Server state uses SWR, client state uses `useState`, Redux is banned.

**Hook Pattern**:

```typescript
// hooks/useCampaigns.ts
export function useCampaigns(page = 1, limit = 10) {
  const { isAuthenticated } = useAuth();
  const key = isAuthenticated ? ["/campaigns", page, limit] : null;

  const { data, error, mutate } = useSWR(key, () =>
    campaignService.getCampaigns(page, limit)
  );

  return { campaigns: data?.info ?? [], mutate };
}
```

**Why**: 85% less code than Redux, automatic caching/revalidation, no manual cache invalidation.

### 3. Permission-Based Access Control

**Pattern**: Authorization checks before rendering, using `hasPermission(resource, action)`.

```typescript
const canCreate = hasPermission("campaigns", "create");
{
  canCreate && <Button onClick={openDialog}>New Campaign</Button>;
}
```

**Why**: Authorization is a domain rule, not a UI detail. Backend must still enforce—this is for UX only.

### 4. Type-Driven Service Contracts

**Pattern**: All services expose explicit TypeScript interfaces. Components never guess response shapes.

**Why**: Types are documentation that never lies. Onboarding takes hours, not days.

## Writing Conventions

### Documentation Style

This repository uses **technical prose**, not marketing copy. Characteristics:

1. **Explicit tradeoffs**: Every decision documents what was rejected and why
2. **Concrete examples**: Claims backed by code snippets from actual implementation
3. **Anti-pattern warnings**: Documents what the project intentionally does NOT do
4. **Evidence-based**: Quantified results (bundle size, LoC, time metrics)

### ADR Format

When writing Architecture Decision Records:

**Structure**:

```markdown
# ADR ###: [Title]

## Status

Accepted/Rejected/Superseded (Date)

## Context

The problem and available options with pros/cons

## Decision

What was chosen and why

## Consequences

Positive/Negative outcomes, tradeoffs accepted

## Compliance

How to verify adherence, when to revisit
```

**Example**: See `ADR/001-service-layer-separation.md` and `ADR/002-swr-over-redux.md`.

## Content Creation Guidelines

### When Documenting Architecture

**DO**:

- Explain the "why behind the what" (not just what was built, but why that approach)
- Include concrete code examples from the actual system
- Document rejected alternatives with reasoning
- Quantify improvements (85% less boilerplate, 60% test coverage)
- Specify when decisions should be revisited

**DON'T**:

- Write generic advice that applies to any project
- Document aspirational practices not yet implemented
- Hide limitations—be explicit about tradeoffs
- Use marketing language or feature lists

### When Writing Case Studies

**Structure** (see `CASE_STUDY.md`):

1. Problem domain and core concepts (domain model)
2. Architectural decisions with alternatives considered
3. Domain boundaries and layer separation rules
4. Testing philosophy (what to test, what to skip)
5. What project intentionally does NOT do
6. Tradeoffs accepted and evolution path
7. Key learnings and real-world results

**Target Audience**: Senior engineers evaluating system thinking, not recruiters scanning for keywords.

## Sanitization Strategy

When converting private client work to public portfolio (see `SANITIZATION_GUIDE.md`):

### Renaming Pattern

- "Campaign" → "Broadcast"
- "Agent" → "Channel"
- "Customer" → "Recipient"
- "Prompt" → "Template"
- "Organization" → "Workspace"

### What to Extract

**Keep**: Core architecture modules (services, hooks, components demonstrating patterns)
**Remove**: Business-specific features that reveal client domain

### Security Checklist

- Git history cleaned (no client names in commits)
- Environment variables sanitized (no production URLs)
- API endpoints genericized
- Business metrics removed from dashboards

## Testing Philosophy (from CASE_STUDY)

### What to Test

**Permission gating** (business rules):

```typescript
it("hides Delete button when user lacks permission", () => {
  renderWithProviders(<CampaignList />, { auth: makeAuth("view") });
  expect(screen.queryByText(/delete/i)).not.toBeInTheDocument();
});
```

**Component integration** (user flows):

```typescript
it("creates campaign when form is valid", async () => {
  const spy = vi.spyOn(campaignService, "createCampaign");
  // Simulate user interaction
  await userEvent.type(nameInput, "Welcome Campaign");
  await userEvent.click(createButton);
  expect(spy).toHaveBeenCalled();
});
```

### What NOT to Test

- Snapshot tests of styled components (breaks on CSS changes)
- Shallow rendering (doesn't catch integration bugs)
- Mocking SWR internals (tests implementation, not behavior)

**Philosophy**: Tests should fail when user-facing behavior changes, not when implementation details change.

## Portfolio Strategy Context

### Target Audience

This documentation targets companies that value:

1. Written reasoning over live demos
2. Decision documentation over feature counts
3. Test philosophy over coverage percentages
4. Change tolerance over clever abstractions

**Specifically mentioned**: Arkency and similar consultancies that prioritize maintainable architecture.

### Fast Track vs. Complete Demo (QUICK_REFERENCE.md)

**Path A**: Apply with case study + ADRs (8 hours)
**Path B**: Extract public demo with sanitized code (16 hours)

**Recommendation**: Path A sufficient for architecture-focused companies.

## Common Patterns

### Adding New Documentation

When documenting a new architectural decision:

1. Create ADR in `ADR/` following numbering sequence (001, 002, 003...)
2. Reference in `CASE_STUDY.md` if it affects overall architecture
3. Update `QUICK_REFERENCE.md` if it changes portfolio strategy
4. Maintain consistent tone: technical prose, explicit tradeoffs, concrete examples

### Blog Post Creation (from QUICK_REFERENCE)

**Title Pattern**: "What I Stopped Doing in [Technology] Projects"

**Structure**:

- Before/After code comparisons
- Why the change (backed by metrics)
- When to reconsider
- Conclusion linking to full case study

## Project-Specific Terminology

- **Service Layer**: `/services` folder containing pure TypeScript HTTP clients
- **Hook Coordination**: `/hooks` folder integrating SWR with services
- **Permission Gating**: RBAC checks using `hasPermission(resource, action)`
- **Optimistic Updates**: UI mutations via SWR's `mutate()` before server confirmation
- **Response Normalization**: Converting messy backend pagination to consistent shape in services

## Workflow Patterns

### Verification Commands (from ADR-001)

```bash
# Verify no axios in components
grep -r "import.*axios" src/pages/ src/components/
# Expected: 0 results

# Verify no React in services
grep -r "import.*react" src/services/
# Expected: 0 results
```

### When to Create New ADRs

Per `QUICK_REFERENCE.md`, suggested ADRs to complete:

- `003-no-client-side-token-refresh.md`
- `004-permission-system-design.md`
- `005-testing-strategy.md`

## Key Success Metrics

Portfolio effectiveness indicators (from QUICK_REFERENCE):

✅ **Working**: Interviewer mentions reading case study before call
✅ **Working**: Interview focuses on architectural decisions, not coding challenges
❌ **Not working**: Interviewer asks "Can you walk me through your project?"
❌ **Not working**: Interview is whiteboard algorithms

**Fix**: Lead with `CASE_STUDY.md` link in every application.

## Content Maintenance

### Review Triggers

- When adding 10+ more documented domains → revisit organization
- When GraphQL mentioned → note in service layer ADR
- When collaborative features needed → reconsider Redux ban (ADR-002)
- Every 6 months → update "Last updated" in ADRs

### Consistency Checks

- All code examples use TypeScript, not JavaScript
- All architectural diagrams follow same ASCII style
- All ADRs include "Compliance" and "When to revisit" sections
- All tradeoffs documented with both pros and cons

---

**Remember**: This repository demonstrates system thinking through documentation, not through working code. When contributing, prioritize clear reasoning over implementation details.
