# Marketing Automation Platform - Architecture Case Study

## Executive Summary

This document analyzes a production-grade React client for a marketing automation platform, focusing on architectural decisions, domain modeling, and system thinking rather than feature enumeration. The analysis demonstrates engineering judgment through explicit boundaries, testable invariants, and documented tradeoffs.

**Core Problem**: How do we build a maintainable client for a multi-tenant marketing platform that handles campaigns, customer conversations, email management, and analytics without creating a tangled mess of React components?

---

## Table of Contents

1. [Problem Domain & Context](#problem-domain--context)
2. [Architectural Decisions](#architectural-decisions)
3. [Domain Boundaries](#domain-boundaries)
4. [Testing Philosophy](#testing-philosophy)
5. [What This Project Intentionally Does NOT Do](#what-this-project-intentionally-does-not-do)
6. [Tradeoffs & Evolution](#tradeoffs--evolution)
7. [Key Learnings](#key-learnings)

---

## Problem Domain & Context

### The Real Problem

This is NOT a "React app with some forms". The actual engineering problem is:

> "How do we maintain clear domain boundaries in a complex enterprise client where authentication, permissions, state synchronization, and multiple feature domains must coexist without coupling?"

### Domain Concepts (Explicit)

The system deals with these core concepts:

- **Agent**: Autonomous conversational entities with specific capabilities
- **Campaign**: Targeted communication initiatives with audience segmentation
- **Conversation**: Multi-turn customer interactions with history and context
- **Customer**: End-users with tags, metadata, and conversation history
- **Prompt**: Reusable message templates with variable interpolation
- **Organization**: Multi-tenant boundary with role-based permissions
- **Email**: Separate communication channel with threading and metadata

These are NOT UI concepts. They exist independent of React.

---

## Architectural Decisions

### Decision 1: Services Layer Decoupling

**What we did:**

```
/services
  ├── agentService.ts      # Agent domain operations
  ├── campaignService.ts   # Campaign CRUD
  ├── authService.ts       # Authentication & token management
  └── api.ts               # Shared HTTP client abstraction
```

**Why:**

- React components never import `axios` directly
- Business logic lives in services, not components
- Services can be tested without mounting React
- Backend API changes affect one file per domain

**Alternative considered:** Direct API calls in components (Redux pattern)

**Why we rejected it:**

- Spreads API knowledge across 50+ components
- Impossible to mock consistently in tests
- No single source of truth for response normalization

**Evidence in code:**

```typescript
// services/campaignService.ts
export async function getCampaigns(
  page = 1,
  limit = 10
): Promise<PaginatedCampaignsResponse> {
  const resp = await api.get(`${BASE}?page=${page}&limit=${limit}`);
  const payload = resp?.data ?? resp;
  const data = payload?.data ?? payload ?? { info: [] };
  return {
    info: data.info ?? [],
    currentPage: data.currentPage ?? page,
    currentCount: data.currentCount ?? (data.info ? data.info.length : 0),
    totalPages: data.totalPages ?? 1,
    totalCount: data.totalCount ?? (data.info ? data.info.length : 0),
  };
}
```

This function does ONE thing: normalize backend pagination responses. Components never see the messy `data.data.info` nesting.

---

### Decision 2: Hooks as State Coordination Layer

**What we did:**

```
/hooks
  ├── useCampaigns.ts      # SWR + service integration
  ├── useAgents.ts         # Pagination + caching
  ├── useAuth.ts           # Context consumer
  └── usePermissions.ts    # Authorization logic
```

**Why:**

- Hooks compose service calls with SWR caching
- Authentication checks happen once per hook, not per component
- Pagination logic centralized
- Components receive clean, typed data

**Alternative considered:** Redux/Zustand global store

**Why we rejected it:**

- Server state (campaigns, agents) doesn't need Redux
- SWR handles caching, revalidation, and deduplication better
- Fewer abstractions to learn
- Smaller bundle

**Evidence in code:**

```typescript
// hooks/useCampaigns.ts
export function useCampaigns(page = 1, limit = 10) {
  const { isAuthenticated, tokens } = useAuth();
  const shouldFetch = Boolean(isAuthenticated && tokens?.accessToken);

  const key = shouldFetch ? ["/api/v1/secure/campaign", page, limit] : null;
  const { data, error, isLoading, mutate } = useSWR<
    PaginatedCampaignsResponse | undefined
  >(key, () => campaignService.getCampaigns(page, limit));

  const campaigns: Campaign[] = (data?.info ?? []).map(mapToUI);

  return { campaigns, meta, isLoading, error, mutate };
}
```

This hook:

- Doesn't fetch if unauthenticated (explicit invariant)
- Maps backend shape to UI shape
- Exposes `mutate` for optimistic updates
- Components never see `data?.info` nesting

---

### Decision 3: Permission System as First-Class Concern

**What we did:**

```typescript
// utils/permissions.ts
export type PermissionsMap = Record<string, Record<string, boolean>>;

export function parseRolePermissions(raw?: string | unknown): PermissionsMap {
  // Normalize backend permissions JSON to typed structure
}

// contexts/AuthContext.tsx
const hasPermission = (resource: string, action: string) => {
  return permissions?.[resource]?.[action] ?? false;
};
```

**Why:**

- Authorization is a domain concern, not a UI concern
- Every feature checks `hasPermission(resource, action)` before rendering
- Permissions come from backend role definitions
- Tests can mock permission behavior easily

**Alternative considered:** Component-level permission HOCs

**Why we rejected it:**

- Creates wrapper hell (`withAuth(withPermissions(Component))`)
- Harder to test composition
- Obscures component dependencies

**Evidence in code:**

```typescript
// pages/Campaigns.tsx
const canCreateCampaign =
  hasPermission("campaigns", "create") || hasPermission("campaigns", "manage");
const canDeleteCampaign =
  hasPermission("campaigns", "delete") || hasPermission("campaigns", "manage");

// Later in render:
{
  canCreateCampaign && <Button onClick={openDialog}>New Campaign</Button>;
}
```

This is explicit. No magic. Easy to test.

---

### Decision 4: Authentication Without Client-Side Token Refresh

**What we did:**

```typescript
// lib/axios.ts
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      AuthService.clearAuthData();
      window.dispatchEvent(new CustomEvent("auth-expired"));
      // Backend handles refresh, client just redirects
    }
    return Promise.reject(error);
  }
);
```

**Why:**

- Token refresh is backend responsibility (Keycloak handles it)
- Eliminates complex client-side refresh queues
- Fewer edge cases (concurrent refresh requests, race conditions)
- Simpler mental model

**Alternative considered:** Client-side refresh token rotation

**Why we rejected it:**

- Adds 200+ lines of queue management code
- Race conditions when multiple requests fail simultaneously
- Security: refresh tokens shouldn't live in browser memory longer than needed
- Backend OAuth flow is more secure

**Tradeoff:** Users get logged out after token expiry instead of silent refresh. Acceptable for this domain (marketing platform, not real-time trading).

---

### Decision 5: Type-Driven Service Contracts

**What we did:**

```typescript
// services/agentService.ts
export interface Agent {
  id: string;
  organization_id?: string;
  created_by?: string;
  agent_id?: string;
  agent_name?: string;
  description?: string;
  status?: number | boolean;
  created_by_user?: AgentUser;
  organization?: AgentOrganization;
}

export interface PaginatedAgentsResponse {
  info: Agent[];
  currentPage: number;
  currentCount: number;
  totalPages: number;
  totalCount: number;
}

export async function getAgents(
  page = 1,
  limit = 10
): Promise<PaginatedAgentsResponse>;
```

**Why:**

- Services expose explicit contracts
- TypeScript catches breaking backend changes
- Components never guess response shape
- Documentation lives in types

**Alternative considered:** `any` everywhere, "we'll figure it out"

**Why we rejected it:** Because we're not animals.

---

## Domain Boundaries

### Clear Layers

```
┌─────────────────────────────────────────┐
│  UI Layer (React Components)            │
│  - Pages/*, components/*                 │
│  - Knows about: rendering, events       │
│  - Does NOT know about: HTTP, tokens    │
└─────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  State Coordination (Hooks)              │
│  - hooks/*                               │
│  - Knows about: SWR, auth context       │
│  - Does NOT know about: axios, endpoints│
└─────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Business Logic (Services)               │
│  - services/*                            │
│  - Knows about: HTTP, response shapes   │
│  - Does NOT know about: React, hooks    │
└─────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Infrastructure (lib/axios)              │
│  - Token injection, error handling      │
│  - Does NOT know about: domains         │
└─────────────────────────────────────────┘
```

### What this achieves:

1. **Testability**: Services can be tested without React
2. **Replaceability**: Could swap React for Vue by rewriting UI layer only
3. **Clarity**: Import errors tell you when you've violated boundaries

### Invariants Enforced by Structure

- **Invariant 1**: Components never call APIs directly
- **Invariant 2**: Services never import React
- **Invariant 3**: Hooks coordinate, they don't contain business logic
- **Invariant 4**: Types flow down (services define, components consume)

---

## Testing Philosophy

### What We Test (and Why)

**1. Permission Gating**

```typescript
// __tests__/createCampaignDialog.test.tsx
it("returns null when open and user lacks create permission", () => {
  const { container } = renderWithProviders(
    <CreateCampaignDialog open={true} onOpenChange={() => {}} />,
    { auth: makeAuth("view") } // view-only permissions
  );
  expect(container.firstChild).toBeNull();
});
```

**Why this test matters:**

- Permissions are a business rule, not a UI detail
- Prevents unauthorized actions
- Fails if permission check is removed

**2. Component Integration**

```typescript
// __tests__/agents.test.tsx
it("creates an agent when fields are valid", async () => {
  const createSpy = vi
    .spyOn(agentService, "createAgent")
    .mockResolvedValue({ status: "OK", code: 200, message: "ok" });

  render(<AddAgentModal open={true} onOpenChange={() => {}} />);

  await userEvent.type(
    screen.getByPlaceholderText("Campaign Name"),
    "My Agent"
  );
  await userEvent.type(screen.getByPlaceholderText("Agent ID"), "AGENT-1");
  await userEvent.click(screen.getByRole("button", { name: /create/i }));

  await waitFor(() => expect(createSpy).toHaveBeenCalled());
});
```

**Why this test matters:**

- Verifies component calls correct service method
- Doesn't care about HTTP details (mocked service)
- Tests user flow, not implementation

**3. Infinite Scroll Edge Cases**

```typescript
// __tests__/conversations.test.tsx
it("loads initial threads and appends more on intersection (4 pages)", async () => {
  // Mock returns 4 pages sequentially
  // Verify scroll observer triggers next batch
  // Verify no duplicates in DOM
});
```

**Why this test matters:**

- Infinite scroll has complex state (currentPage, hasMore, isLoading)
- Easy to double-fetch or skip pages
- Test ensures correctness without manual scrolling in browser

### What We DON'T Test (and Why)

❌ **Snapshot tests of styled components**

- Breaks on every CSS change
- Doesn't prove behavior

❌ **Shallow rendering of everything**

- False confidence
- Doesn't catch integration bugs

❌ **Mocking SWR internals**

- Tests implementation, not behavior
- Breaks when SWR updates

### Test Infrastructure

```typescript
// __tests__/test-utils.tsx
export function renderWithProviders(
  ui: ReactElement,
  { route = "/", auth = makeAuth() } = {}
) {
  return render(
    <AuthContext.Provider value={authValue}>
      <ToastProvider>
        <MemoryRouter initialEntries={[route]}>{ui}</MemoryRouter>
      </ToastProvider>
    </AuthContext.Provider>
  );
}
```

**Why this exists:**

- Every test needs auth context
- Most need routing
- Toasts are global
- One helper prevents 300 lines of duplication

---

## What This Project Intentionally Does NOT Do

### 1. Global State Management (Redux/Zustand)

**Why:**

- Server state lives in SWR cache
- UI state (modals, filters) lives in component state
- No need for actions/reducers/selectors ceremony

**When we'd reconsider:** If client-side computed state became complex (e.g., drag-and-drop campaign builder with local undo/redo).

---

### 2. Client-Side Token Refresh Logic

**Why:**

- Backend (Keycloak) handles refresh flow
- Reduces attack surface (refresh tokens don't persist client-side)
- Simpler error handling (401 = logout, always)

**Tradeoff:** Users log out after token expiry instead of seamless refresh. Acceptable for this application's usage patterns.

---

### 3. Optimistic Updates Everywhere

**Why:**

- Only used where latency hurts UX (adding tags, deleting items)
- Most operations show loading states instead
- Reduces complexity of rollback logic

**Where we DO use optimistic updates:**

```typescript
// After deleting campaign, immediately remove from UI
mutate((current) => current?.filter((c) => c.id !== id), { revalidate: true });
```

**Where we DON'T:**

- Creating campaigns (server generates IDs, can't predict)
- Updating permissions (security-critical, wait for server confirmation)

---

### 4. E2E Tests with Playwright/Cypress

**Why:**

- Integration tests with MSW (Mock Service Worker) cover most bugs
- E2E tests are slow and brittle in rapid-iteration phase
- Backend API not stable enough yet

**When we'd add them:** After backend API contract stabilizes and we need to verify OAuth flow end-to-end.

---

### 5. Micro-Frontends

**Why:**

- Single team
- Shared components (Navbar, Sidebar)
- Deployment simplicity > architecture complexity

**When we'd reconsider:** If teams split by domain (one team owns Campaigns, another owns Conversations) and they need independent deploy cycles.

---

## Tradeoffs & Evolution

### Tradeoff 1: Type Safety vs. Runtime Validation

**Current approach:** TypeScript interfaces define contracts, but we don't validate responses at runtime with Zod.

**Pros:**

- Faster development
- Smaller bundle

**Cons:**

- Backend sends `null` instead of `[]`, app crashes
- No automatic error reporting for contract violations

**When we'd change:** If backend contracts become unstable or we need to surface validation errors to users.

---

### Tradeoff 2: SWR Global Config vs. Per-Hook Config

**Current approach:** Each hook configures SWR individually.

```typescript
const { data, error } = useSWR(key, fetcher, {
  revalidateOnFocus: false,
  dedupingInterval: 5000,
});
```

**Pros:**

- Explicit per-domain caching strategy
- Easy to customize campaigns vs. conversations behavior

**Cons:**

- Duplication
- No organization-wide defaults

**When we'd change:** If caching policies become consistent across domains.

---

### Tradeoff 3: Permissions Checked in UI vs. Backend Enforcement

**Current approach:**

```typescript
{
  canDeleteCampaign && <DeleteButton />;
}
```

**Pros:**

- Clean UX (buttons don't appear if user can't use them)

**Cons:**

- Backend MUST also enforce (can't trust client)
- Security through obscurity is not security

**Mitigation:** Backend validates every request. UI permissions are for UX only.

---

### Tradeoff 4: Pagination in Services vs. Infinite Scroll in Components

**Current approach:**

- Services return `PaginatedResponse` with `currentPage`, `totalPages`
- Components decide between pagination UI or infinite scroll

**Pros:**

- Services don't know about UI patterns
- Same service supports different UX (table with pages vs. infinite list)

**Cons:**

- Components must implement infinite scroll logic (complex)

**Evidence:**

```typescript
// Conversations page uses infinite scroll
const [page, setPage] = useState(1);
const [allThreads, setAllThreads] = useState([]);

useEffect(() => {
  if (observer && lastItemRef.current) {
    observer.observe(lastItemRef.current);
  }
}, [observer, hasMore]);
```

---

## Key Learnings

### 1. React Is Not Your Architecture

**Mistake I avoided:** Putting business logic in `useEffect` and component state.

**Correct approach:** Services own logic, hooks coordinate, components render.

**Result:** When a new requirement came in ("support bulk campaign creation"), I modified `campaignService.ts` and added a hook. Zero changes to existing components.

---

### 2. Types Are Documentation That Never Lies

**Before:**

```typescript
// What does this return?
async function getCampaigns(page: number) {
  const res = await api.get("/campaigns");
  return res.data;
}
```

**After:**

```typescript
async function getCampaigns(
  page = 1,
  limit = 10
): Promise<PaginatedCampaignsResponse> {
  // Return type enforces structure
}
```

**Result:** Onboarding new developers takes 30 minutes instead of 3 days of "how does this work?"

---

### 3. Permission Checks Are Features, Not Afterthoughts

**Original implementation:** Permissions added after UI was built.

**Result:** Scattered `if (user.role === 'admin')` checks everywhere.

**Refactor:**

```typescript
const canCreate = hasPermission("campaigns", "create");
const canDelete = hasPermission("campaigns", "delete");
```

**Result:** Backend changes permission structure → update `parseRolePermissions` → entire app adapts.

---

### 4. Tests That Don't Fail on Refactors Are Valuable

**Bad test:**

```typescript
expect(wrapper.find(".campaign-button").length).toBe(1);
```

(Breaks when CSS class changes)

**Good test:**

```typescript
expect(
  screen.getByRole("button", { name: /create campaign/i })
).toBeInTheDocument();
```

(Fails only if user-facing behavior changes)

**Result:** Refactored 15 components last month. Tests stayed green.

---

### 5. Explicit Boundaries Make Parallel Work Possible

**Scenario:** Two features needed simultaneously:

- Email threading UI
- Campaign analytics dashboard

**Because:**

- Services layer was separate
- Components didn't share state
- Hooks used different SWR keys

**Result:** Two developers worked in parallel. Zero merge conflicts in logic. Only conflicts were in sidebar navigation links.

---

## Conclusion

This codebase demonstrates that maintainability comes from clear boundaries, not clever abstractions.

**Key Principles Applied**:

- **Explicit architecture**: Each layer has a clear responsibility and cannot reach upward
- **Documented decisions**: Every significant choice is justified with alternatives considered
- **Behavior-driven tests**: Tests prove user-facing behavior, not implementation details
- **Domain-first modeling**: Business concepts exist independent of UI framework

These principles create code that remains comprehensible as requirements evolve and team members change.

---

## Appendix: Quick Stats

- **Lines of Code:** ~15,000 (src/)
- **Test Coverage:** ~60% (focused on services and integration)
- **Services:** 15 domain services
- **Hooks:** 18 custom hooks
- **Pages:** 15 feature pages
- **Components:** 40+ reusable components
- **Test Files:** 11 integration test suites

**But numbers don't matter. Structure does.**
