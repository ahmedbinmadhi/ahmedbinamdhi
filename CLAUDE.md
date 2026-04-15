# Paperclip — AI Agent Company Orchestration Platform

> Reference analysis of [paperclipai/paperclip](https://github.com/paperclipai/paperclip) — Open-source orchestration for zero-human companies.

---

## 1. Project Overview

**Paperclip** is an open-source Node.js server and React dashboard that orchestrates teams of AI agents to run a business autonomously. Users define business goals, assemble teams of AI agents with different roles, set budgets, and monitor agent performance through a unified dashboard.

- **Repository**: https://github.com/paperclipai/paperclip
- **License**: MIT
- **Stars**: 53.6k+ | **Forks**: 9k+ | **Language**: TypeScript (97.2%)
- **Launched**: March 2026
- **Tagline**: "Built for people who want to run companies, not babysit agents."

### Vision

While individual tools like Claude Code, Codex, or Cursor are "employees," Paperclip is "the company." It provides the organizational layer above individual agents — the management structure, governance, budgeting, and task coordination that turns isolated AI workers into a functioning organization.

### What Paperclip Is NOT

| Not This | Why |
|---|---|
| Chatbot | No conversational UI — it's a management dashboard |
| Agent Framework | Does not build agents — it orchestrates existing ones |
| Workflow Builder | No drag-and-drop pipelines |
| Prompt Manager | Does not manage prompts |
| Single-Agent Tool | Designed for multi-agent teams |
| Code Review Tool | Manages entire business operations, not just code |

---

## 2. Core Concept — "Company as an Operating System"

Paperclip models a business as a software system:

```
Company (OS)
├── Goal (Mission/OKR)
│   ├── Project (Initiative)
│   │   ├── Issue (Task/Ticket)
│   │   │   ├── Agent Assignment
│   │   │   ├── Comments / Audit Log
│   │   │   └── Work Products (Artifacts)
│   │   └── Workspace (Execution Environment)
│   └── Sub-Goals
├── Org Chart (Hierarchy)
│   ├── CEO Agent
│   ├── CTO Agent
│   │   ├── Engineer Agent 1
│   │   └── Engineer Agent 2
│   ├── Designer Agent
│   └── Marketing Agent
├── Budget (Financial Controls)
│   ├── Per-Agent Limits
│   ├── Cost Tracking
│   └── Auto-Throttling
├── Governance (Approvals & Controls)
│   ├── Hire Approvals
│   ├── Strategy Overrides
│   └── Config Versioning + Rollback
└── Heartbeat (Scheduling)
    ├── Wake Schedule per Agent
    ├── Context Persistence
    └── Execution Logging
```

### Three-Step Workflow

1. **Define the Goal** — e.g., "Build an AI note-taking app to $1M MRR"
2. **Hire the Team** — CEO, CTO, engineers, designers, marketers — any bot from any provider
3. **Approve and Run** — Review strategy, set budgets, monitor from dashboard

---

## 3. Technology Stack

### Core Runtime

| Technology | Purpose | Version |
|---|---|---|
| **Node.js** | Server runtime | 20+ |
| **TypeScript** | Primary language | ~97.2% of codebase |
| **pnpm** | Package manager (monorepo workspaces) | 9.15+ |
| **PostgreSQL** | Primary database (embedded for dev) | - |
| **Drizzle ORM** | Database schema, migrations, queries | - |
| **React** | UI framework | - |
| **Vite** | Frontend build tool / dev server | - |

### Testing

| Technology | Purpose |
|---|---|
| **Vitest** | Unit testing framework |
| **Playwright** | End-to-end browser testing |

### Infrastructure

| Technology | Purpose |
|---|---|
| **Docker** | Containerization |
| **Tailscale** | Remote/VPN access |
| **esbuild** | CLI bundling |
| **Embedded PostgreSQL** | Zero-config local development |

### Agent Integrations (Adapters)

| Adapter | Provider |
|---|---|
| `claude-local` | Anthropic Claude |
| `codex-local` | OpenAI Codex |
| `cursor-local` | Cursor IDE |
| `gemini-local` | Google Gemini |
| `openclaw-gateway` | OpenClaw |
| `opencode-local` | OpenCode |
| `pi-local` | Pi |

---

## 4. Architecture Overview

### Monorepo Structure

```
paperclip/
├── cli/                          # CLI tool (npx paperclipai)
│   └── src/
├── server/                       # API server (Express-style)
│   └── src/
│       ├── adapters/             # Agent provider integrations
│       │   ├── http/             # HTTP-based adapters
│       │   ├── process/          # Process-based adapters
│       │   ├── registry.ts       # Adapter registration/discovery
│       │   ├── types.ts          # Adapter interface definitions
│       │   └── plugin-loader.ts  # Dynamic adapter loading
│       ├── auth/                 # Authentication logic
│       ├── middleware/           # Request middleware
│       ├── routes/               # API endpoints (~28 files)
│       ├── services/             # Business logic (~40+ files)
│       ├── storage/              # Data persistence layer
│       ├── realtime/             # WebSocket / real-time events
│       ├── secrets/              # Secret/credential management
│       └── types/                # TypeScript type definitions
├── ui/                           # React frontend (Vite)
│   └── src/
│       ├── pages/                # ~30 page components
│       ├── components/           # Rich component library
│       ├── api/                  # API client layer
│       ├── hooks/                # Custom React hooks
│       ├── context/              # React Context state management
│       ├── lib/                  # Utilities
│       ├── adapters/             # Frontend adapter integration
│       └── plugins/              # Plugin UI extensions
├── packages/
│   ├── db/                       # Database (Drizzle ORM)
│   │   └── src/
│   │       ├── schema/           # 66 table definitions
│   │       └── migrations/       # DB migrations
│   ├── adapters/                 # Agent adapter implementations
│   │   ├── claude-local/
│   │   ├── codex-local/
│   │   ├── cursor-local/
│   │   ├── gemini-local/
│   │   ├── openclaw-gateway/
│   │   ├── opencode-local/
│   │   └── pi-local/
│   ├── shared/                   # Shared types & utilities
│   ├── plugins/                  # Plugin system
│   │   ├── sdk/                  # Plugin SDK
│   │   ├── create-paperclip-plugin/  # Scaffolding tool
│   │   └── examples/             # Example plugins
│   ├── mcp-server/               # Model Context Protocol server
│   └── adapter-utils/            # Adapter helper utilities
├── skills/                       # Agent skill definitions
│   ├── paperclip/                # Core skills
│   ├── paperclip-create-agent/   # Agent creation skill
│   ├── paperclip-create-plugin/  # Plugin creation skill
│   └── para-memory-files/        # Memory/file management
├── tests/                        # Test suites
├── evals/                        # Evaluation frameworks
├── docker/                       # Docker configurations
├── scripts/                      # Utility scripts
└── docs/                         # Documentation
```

### Layered Server Architecture

```
┌─────────────────────────────────────────────────┐
│                   CLI / UI                       │
│         (React Dashboard / npx CLI)              │
├─────────────────────────────────────────────────┤
│                  API Routes                      │
│   agents, companies, issues, goals, budgets,     │
│   approvals, costs, projects, routines, plugins  │
├─────────────────────────────────────────────────┤
│               Middleware Layer                    │
│   auth, agent-auth-jwt, redaction, board-claim   │
├─────────────────────────────────────────────────┤
│               Services Layer                     │
│   agents, companies, issues, budgets, heartbeat, │
│   approvals, costs, workspace, plugins, cron     │
├─────────────────────────────────────────────────┤
│              Storage / DB Layer                   │
│   Drizzle ORM → PostgreSQL (66 tables)           │
├─────────────────────────────────────────────────┤
│            Adapter Layer (Agents)                 │
│   claude, codex, cursor, gemini, openclaw, etc.  │
├─────────────────────────────────────────────────┤
│              Real-time Layer                      │
│   WebSocket live events, activity streaming       │
└─────────────────────────────────────────────────┘
```

---

## 5. Data Model (66 Schema Tables)

All tables defined via Drizzle ORM in `packages/db/src/schema/`.

### Agent Domain

| Table | Purpose |
|---|---|
| `agents` | Core agent records (name, role, provider, config) |
| `agent_api_keys` | Bearer API keys per agent (hashed at rest) |
| `agent_config_revisions` | Versioned agent configuration history |
| `agent_runtime_state` | Persistent state across heartbeat sessions |
| `agent_task_sessions` | Active task session tracking |
| `agent_wakeup_requests` | Pending heartbeat wakeup queue |

### Company Domain

| Table | Purpose |
|---|---|
| `companies` | Company records with isolation boundaries |
| `company_logos` | Company branding assets |
| `company_memberships` | User-to-company associations |
| `company_secrets` | Encrypted company-level secrets |
| `company_secret_versions` | Secret version history |
| `company_skills` | Skills assigned to a company |
| `company_user_sidebar_preferences` | Per-user UI preferences per company |

### Issue / Task Domain

| Table | Purpose |
|---|---|
| `issues` | Core task/ticket records |
| `issue_comments` | Thread of comments on issues |
| `issue_approvals` | Approval status per issue |
| `issue_attachments` | Files attached to issues |
| `issue_documents` | Documents linked to issues |
| `issue_execution_decisions` | Execution policy decisions |
| `issue_inbox_archives` | Archived inbox items |
| `issue_labels` | Label assignments |
| `issue_read_states` | Read/unread tracking |
| `issue_relations` | Parent/child/blocking relationships |
| `issue_work_products` | Output artifacts from issue work |

### Budget & Finance Domain

| Table | Purpose |
|---|---|
| `budget_policies` | Per-agent monthly budget limits and rules |
| `budget_incidents` | Budget violation/throttle events |
| `cost_events` | Granular cost tracking per operation |
| `finance_events` | Financial event ledger |

### Heartbeat & Execution Domain

| Table | Purpose |
|---|---|
| `heartbeat_runs` | Heartbeat execution records |
| `heartbeat_run_events` | Events within a heartbeat run |
| `execution_workspaces` | Agent execution environments |
| `workspace_operations` | Operations performed in workspaces |
| `workspace_runtime_services` | Runtime services for workspaces |

### Governance & Access Domain

| Table | Purpose |
|---|---|
| `approvals` | General approval records |
| `approval_comments` | Comments on approvals |
| `principal_permission_grants` | Role-based permission assignments |
| `instance_settings` | Global instance configuration |
| `instance_user_roles` | User role assignments |
| `auth` | Authentication records |
| `board_api_keys` | Board-level API keys |
| `cli_auth_challenges` | CLI authentication challenges |
| `invites` | User invitation records |
| `join_requests` | Company join requests |

### Content & Documents Domain

| Table | Purpose |
|---|---|
| `documents` | Document records |
| `document_revisions` | Document version history |
| `assets` | File/asset storage records |
| `labels` | Label definitions |

### Goals & Projects Domain

| Table | Purpose |
|---|---|
| `goals` | Company/team goal definitions |
| `projects` | Project records |
| `project_goals` | Goal-to-project mappings |
| `project_workspaces` | Workspace-to-project mappings |
| `routines` | Scheduled routine definitions |

### Plugin Domain

| Table | Purpose |
|---|---|
| `plugins` | Installed plugin records |
| `plugin_config` | Plugin configuration |
| `plugin_company_settings` | Per-company plugin settings |
| `plugin_entities` | Plugin-managed entities |
| `plugin_jobs` | Plugin background jobs |
| `plugin_logs` | Plugin execution logs |
| `plugin_state` | Plugin persistent state |
| `plugin_webhooks` | Plugin webhook registrations |

### UI & Activity Domain

| Table | Purpose |
|---|---|
| `activity_log` | System-wide activity log |
| `feedback_exports` | Exported feedback data |
| `feedback_votes` | User feedback votes |
| `inbox_dismissals` | Inbox notification dismissals |
| `user_sidebar_preferences` | User UI preferences |

---

## 6. Server Architecture

### API Routes (`server/src/routes/`)

| Route File | Domain |
|---|---|
| `agents.ts` | Agent CRUD, configuration |
| `companies.ts` | Company management |
| `issues.ts` | Issue/ticket CRUD |
| `issues-checkout-wakeup.ts` | Agent issue checkout + wakeup |
| `goals.ts` | Goal management |
| `projects.ts` | Project management |
| `approvals.ts` | Approval workflows |
| `costs.ts` | Cost tracking & reporting |
| `dashboard.ts` | Dashboard aggregations |
| `activity.ts` | Activity feed |
| `adapters.ts` | Adapter management |
| `company-skills.ts` | Skill assignment |
| `execution-workspaces.ts` | Workspace management |
| `routines.ts` | Scheduled routines |
| `secrets.ts` | Secret management |
| `plugins.ts` | Plugin management |
| `plugin-ui-static.ts` | Plugin static asset serving |
| `health.ts` | Health check endpoint |
| `llms.ts` | LLM-related endpoints |
| `access.ts` | Access control |
| `authz.ts` | Authorization |
| `assets.ts` | Asset management |
| `instance-settings.ts` | Instance configuration |
| `inbox-dismissals.ts` | Inbox management |
| `sidebar-badges.ts` | UI sidebar badges |
| `sidebar-preferences.ts` | UI sidebar preferences |
| `org-chart-svg.ts` | SVG org chart rendering |

### Services Layer (`server/src/services/`)

**Core Business Services:**
- `agents.ts` — Agent lifecycle (create, configure, activate, deactivate)
- `agent-instructions.ts` — Agent instruction management
- `agent-permissions.ts` — Agent permission enforcement
- `companies.ts` — Company CRUD and management
- `company-skills.ts` — Skill assignment to companies
- `company-portability.ts` — Import/export company configurations
- `company-export-readme.ts` — Export documentation generation

**Issue & Work Management:**
- `issues.ts` — Issue CRUD, assignment, status transitions
- `issue-approvals.ts` — Issue-level approval workflows
- `issue-assignment-wakeup.ts` — Agent wakeup on issue assignment
- `issue-execution-policy.ts` — Execution rules enforcement
- `issue-goal-fallback.ts` — Goal inheritance/fallback logic
- `approvals.ts` — General approval engine
- `work-products.ts` — Output artifact tracking

**Execution & Workspace:**
- `execution-workspaces.ts` — Workspace lifecycle
- `execution-workspace-policy.ts` — Workspace policies
- `workspace-runtime.ts` — Runtime management
- `workspace-operations.ts` — Operation tracking
- `workspace-operation-log-store.ts` — Operation audit logs

**Financial:**
- `budgets.ts` — Budget policy enforcement
- `costs.ts` — Cost aggregation and reporting
- `finance.ts` — Financial event processing
- `quota-windows.ts` — Quota window management

**Scheduling & Monitoring:**
- `heartbeat.ts` — Heartbeat scheduling engine
- `heartbeat-run-summary.ts` — Run summary generation
- `cron.ts` — Cron-based scheduling
- `activity.ts` — Activity tracking
- `activity-log.ts` — Activity logging
- `live-events.ts` — Real-time event broadcasting

**Plugin System:**
- Plugin loader, registry, validators, job coordination, state management, runtime sandboxing

### Authentication & Security

- `auth/` — User authentication
- `agent-auth-jwt.ts` — JWT-based agent authentication
- `board-claim.ts` — Board ownership claims
- `secrets/` — Secret management (encrypted at rest)
- `redaction.ts` / `log-redaction.ts` — Sensitive data masking in logs

---

## 7. UI Architecture

### Technology

- **React** + **TypeScript** with **Vite** bundler
- **React Context** for state management
- **Custom hooks** for business logic
- **API abstraction layer** for backend communication
- **Component-based** architecture with pages routing

### Pages (~30 screens)

**Dashboard & Activity:**
- `Dashboard.tsx` — Main overview with metrics and status
- `Activity.tsx` — Activity feed / history
- `Inbox.tsx` — Notifications and action items

**Agent Management:**
- `Agents.tsx` — Agent roster listing
- `AgentDetail.tsx` — Individual agent config and status
- `NewAgent.tsx` — Agent creation wizard

**Company & Organization:**
- `Companies.tsx` — Company management
- `CompanySettings.tsx` — Company configuration
- `CompanySkills.tsx` — Skill management
- `CompanyExport.tsx` / `CompanyImport.tsx` — Portability
- `Org.tsx` — Organization overview
- `OrgChart.tsx` — Visual hierarchy

**Goals & Routines:**
- `Goals.tsx` / `GoalDetail.tsx` — Goal management
- `Routines.tsx` / `RoutineDetail.tsx` — Scheduled routines

**Issues & Projects:**
- `Issues.tsx` / `IssueDetail.tsx` — Task management
- `MyIssues.tsx` — Personal task view
- `Projects.tsx` / `ProjectDetail.tsx` — Project management
- `ProjectWorkspaceDetail.tsx` — Workspace view

**Governance:**
- `Approvals.tsx` / `ApprovalDetail.tsx` — Approval workflows
- `Costs.tsx` — Cost tracking dashboard

**Administration:**
- `InstanceSettings.tsx` — Instance configuration
- `InstanceGeneralSettings.tsx` — General settings
- `InstanceExperimentalSettings.tsx` — Feature flags
- `AdapterManager.tsx` — Adapter management
- `PluginManager.tsx` / `PluginPage.tsx` / `PluginSettings.tsx` — Plugin management

**Auth:**
- `Auth.tsx` — Authentication
- `CliAuth.tsx` — CLI authorization flow

### Component Library

**Dialogs:** NewAgentDialog, NewGoalDialog, NewIssueDialog, NewProjectDialog, ExecutionWorkspaceCloseDialog, DocumentDiffModal, ImageGalleryModal, PathInstructionsModal, RoutineRunVariablesDialog

**Cards:** AccountingModelCard, ApprovalCard, BillerSpendCard, BudgetIncidentCard, BudgetPolicyCard, FinanceBillerCard, FinanceKindCard, FinanceTimelineCard, MetricCard, ProjectWorkspaceSummaryCard, ProviderQuotaCard

**Issue Components:** IssueRow, IssuesList, IssueColumns, IssueProperties, IssueGroupHeader, IssueLinkQuicklook, IssuesQuicklook, IssueFiltersPopover, IssueDocumentsSection, IssueChatThread, IssueWorkspaceCard

**Agent Components:** ActiveAgentsPanel, AgentActionButtons, AgentConfigForm, AgentIconPicker, AgentProperties

**Data Display:** ActivityCharts, ActivityRow, EntityRow, KanbanBoard, FilterBar, BreadcrumbBar, PageTabBar

**Editors:** InlineEditor, MarkdownEditor, MarkdownBody, EnvVarEditor, JsonSchemaForm

**Utilities:** CommandPalette, CompanySwitcher, Layout, Identity, CopyText, PageSkeleton, OutputFeedbackButtons, KeyboardShortcutsCheatsheet

---

## 8. Agent System

### Adapter Pattern

Paperclip uses a **registry-based adapter pattern** to support multiple AI providers. Each adapter implements a standard interface defined in `server/src/adapters/types.ts` and registers via `server/src/adapters/registry.ts`.

```
Adapter Interface
├── registerServerAdapter()    — Register an adapter at runtime
├── unregisterServerAdapter()  — Remove an adapter
├── requireServerAdapter()     — Get adapter or throw
├── assertKnownAdapterType()   — Validate adapter type exists
└── createServerAdapter()      — Factory with ALL fields including detectModel
```

### Adapter Types

| Type | Transport | Description |
|---|---|---|
| **Process-based** (`*-local`) | Spawns local process | Claude, Codex, Cursor, Gemini, OpenCode, Pi |
| **Gateway** (`*-gateway`) | HTTP API calls | OpenClaw (remote agent service) |
| **HTTP** | REST API | Generic HTTP-based agents |
| **Plugin** | Dynamic loading | External adapters via `~/.paperclip/adapter-plugins.json` |

### Agent Lifecycle

```
Create Agent → Configure (role, provider, adapter, instructions)
     → Set Budget → Assign to Org Chart Position
     → Activate → Receives Heartbeats
     → Checks for assigned issues → Executes work
     → Reports results → Cost tracked
     → Can be paused / reconfigured / terminated
```

### Agent Security Model

- Agent access uses **bearer API keys** (`agent_api_keys` table), hashed at rest
- Agent keys are scoped — **cannot access other companies**
- JWT-based authentication for agent-to-server communication
- Config versioning with rollback capability

### Key Invariants

- **Single-assignee task model** — one agent per issue at a time
- **Atomic issue checkout** — prevents double-work
- **Budget hard-stop** — auto-pause when budget exceeded

---

## 9. Plugin System

### Architecture

```
packages/plugins/
├── sdk/                        # Plugin development SDK
├── create-paperclip-plugin/    # Scaffolding CLI tool
└── examples/                   # Reference implementations
```

### Plugin Capabilities

Plugins extend Paperclip through:
- **Custom adapters** — New agent providers
- **Webhooks** — External event integration
- **Background jobs** — Async processing
- **Custom entities** — Domain-specific data
- **Company-level settings** — Per-company configuration
- **UI extensions** — Custom plugin pages and settings

### Plugin Data Model

| Table | Purpose |
|---|---|
| `plugins` | Plugin registry |
| `plugin_config` | Global plugin config |
| `plugin_company_settings` | Per-company settings |
| `plugin_entities` | Plugin-managed data |
| `plugin_jobs` | Background job queue |
| `plugin_logs` | Execution logs |
| `plugin_state` | Persistent state |
| `plugin_webhooks` | Webhook registrations |

### External Adapter Plugins

Custom adapters load dynamically via `~/.paperclip/adapter-plugins.json` without modifying core code. The server's `plugin-loader.ts` handles discovery and registration.

---

## 10. Heartbeat System

The heartbeat is Paperclip's core scheduling mechanism — agents don't run continuously but **wake on schedule**, check for work, act, and sleep.

### How It Works

```
┌─────────────────────────────────────────────┐
│              Heartbeat Scheduler             │
│         (cron.ts + heartbeat.ts)             │
├─────────────────────────────────────────────┤
│  1. Timer fires per agent's schedule         │
│  2. Agent wakes with persisted context       │
│  3. Checks assigned issues / wakeup requests │
│  4. Executes work in execution workspace     │
│  5. Reports results, logs events             │
│  6. Cost recorded, state persisted           │
│  7. Agent sleeps until next heartbeat        │
└─────────────────────────────────────────────┘
```

### Benefits

- **Cost efficiency** — Agents only consume compute when there's work
- **Predictable spending** — Budget controls enforced per heartbeat
- **Audit trail** — Every heartbeat run is logged with events
- **Context persistence** — State carries across sessions via `agent_runtime_state`

### Related Tables

- `heartbeat_runs` — Execution records
- `heartbeat_run_events` — Events within runs
- `agent_wakeup_requests` — Triggered (non-scheduled) wakeups
- `agent_runtime_state` — Persistent context between heartbeats

---

## 11. Budget & Cost Management

### Budget Policies

Each agent has configurable budget policies (`budget_policies` table):
- **Monthly cost limits** per agent
- **Auto-throttling** when approaching limits
- **Hard-stop auto-pause** when budget is exceeded
- **Quota windows** for time-based spend tracking

### Cost Tracking

```
Agent Action → cost_events (granular per-operation)
           → finance_events (ledger entries)
           → budget_incidents (violations/throttles)
           → Aggregated in Costs dashboard
```

### Financial Components (UI)

- `BillerSpendCard` — Per-provider spend visualization
- `BudgetIncidentCard` — Budget violation alerts
- `BudgetPolicyCard` — Policy configuration
- `FinanceBillerCard` — Provider billing breakdown
- `FinanceKindCard` — Cost categorization
- `FinanceTimelineCard` — Spend over time
- `ProviderQuotaCard` — Provider quota status
- `AccountingModelCard` — Accounting model display

---

## 12. Governance & Approvals

### Approval Workflow

```
Action Proposed (hire, strategy change, config update)
    → Approval Created (approvals table)
    → Comments Added (approval_comments)
    → Human Reviews in Approvals page
    → Approved / Rejected
    → If approved: action executes
    → If rejected: rollback or cancel
```

### Governance Controls

- **Hire approvals** — Human approves before agent joins
- **Strategy overrides** — Human can override agent-proposed strategies
- **Config versioning** — All agent configs versioned (`agent_config_revisions`)
- **Rollback** — Revert to any previous configuration
- **Execution policies** — Rules governing how/when agents can execute
- **Permission grants** — Role-based access via `principal_permission_grants`

### Issue-Level Approvals

- `issue_approvals` — Per-issue approval gates
- `issue_execution_decisions` — Logged decisions about execution

---

## 13. Multi-Company Support

### Data Isolation

- Single deployment manages **unlimited companies**
- Complete data isolation between companies
- Agent API keys **scoped to their company** — cannot cross boundaries
- Per-company secrets, skills, settings, and budgets

### Company Portability

```
Company Export (company-portability.ts)
├── Org chart with all agent configurations
├── Skills and routines
├── Goal structures
├── Budget policies
└── Packaged as importable template

Company Import
├── Upload exported package
├── Creates new company instance
├── All agents, goals, skills restored
└── Runs independently
```

### Clipmart (Planned)

A marketplace for pre-built company templates — download and run entire AI companies with one click. Browse templates with full org structures, agent configs, and skills.

---

## 14. Key Features (Detailed Catalog)

### F1: Multi-Agent Orchestration
- Coordinate agents from different providers in one system
- Unified management regardless of underlying AI model
- "If it can receive a heartbeat, it's hired"

### F2: Organizational Structure (Org Chart)
- Visual hierarchy with roles and reporting lines
- CEO → CTO → Engineers pattern
- SVG rendering for org chart visualization
- Role-based task delegation

### F3: Goal-Aligned Execution
- Every task traces back to company mission
- Goal → Project → Issue hierarchy
- Sub-goals for cascading objectives
- Goal-aware execution with full ancestry tracking

### F4: Heartbeat Scheduling
- Configurable wake schedules per agent
- Context persistence across sessions
- Triggered wakeups for urgent work
- Scheduled routines with variable support

### F5: Budget Management
- Monthly per-agent cost limits
- Auto-throttling approaching limits
- Hard-stop when exceeded
- Cost tracking per operation
- Financial event ledger
- Provider quota monitoring

### F6: Ticket System (Issues)
- Persistent, traced conversations
- Immutable audit logs
- Labels, relations (parent/child/blocking)
- Work products / artifacts
- Read state tracking
- Document attachments

### F7: Governance Controls
- Approval gates for critical actions
- Config versioning and rollback
- Execution policies
- Agent termination capability
- Permission management

### F8: Execution Workspaces
- Isolated execution environments per agent
- Workspace lifecycle management
- Operation logging and audit
- Runtime service management

### F9: Plugin System
- SDK for plugin development
- Scaffolding tool (create-paperclip-plugin)
- Custom adapters, webhooks, jobs
- Per-company plugin settings
- Plugin UI pages

### F10: Company Portability
- Export entire company configuration
- Import and run company templates
- Includes org chart, skills, goals, budgets

### F11: Skills Management
- Runtime skill injection without retraining
- Company-level skill assignment
- Skill definitions for agents

### F12: Project Management
- Projects with workspaces
- Goal-to-project mapping
- Workspace-level operations

### F13: Document Management
- Document creation and versioning
- Revision history
- Issue-document linking
- Diff viewing (DocumentDiffModal)

### F14: Real-time Dashboard
- Live event streaming
- Activity charts and feeds
- Metric cards
- Sidebar badges
- Kanban board view

### F15: Mobile-Ready Interface
- Responsive React UI
- Accessible from various devices

### F16: CLI Tool
- `npx paperclipai onboard` — Quick setup
- `paperclipai configure` — Edit settings
- LAN and Tailscale binding modes
- CLI authentication flow

### F17: MCP Integration
- Model Context Protocol server
- Exposes Paperclip capabilities as MCP tools/resources
- Enables AI agent integration via MCP

### F18: Secret Management
- Encrypted company-level secrets
- Secret versioning
- Secure credential management for agents

---

## 15. User Stories

### Persona: Company Owner (Human Operator)

| ID | Story | Acceptance Criteria |
|---|---|---|
| CO-01 | As a company owner, I want to define a business goal so that all agent work aligns to my mission | Goal created, visible in Goals page, traceable to issues |
| CO-02 | As a company owner, I want to hire AI agents from different providers so I can build the best team | Can add agents from Claude, Codex, Cursor, Gemini, OpenClaw, etc. |
| CO-03 | As a company owner, I want to set monthly budgets per agent so I control costs | Budget policy created, auto-throttle works, hard-stop triggers |
| CO-04 | As a company owner, I want to view an org chart so I understand team structure | Org chart SVG renders with roles and reporting lines |
| CO-05 | As a company owner, I want to approve agent hires before they start so I maintain governance | Approval created, requires human action before agent activates |
| CO-06 | As a company owner, I want to override agent strategy when needed | Can reject agent proposals and provide alternative direction |
| CO-07 | As a company owner, I want to see a dashboard with cost, activity, and status metrics | Dashboard shows MetricCards, ActivityCharts, agent status |
| CO-08 | As a company owner, I want to export my company config to reuse or share | Export includes org chart, skills, goals, budgets as template |
| CO-09 | As a company owner, I want to import a pre-built company template to get started quickly | Import creates full company with agents, goals, skills |
| CO-10 | As a company owner, I want to manage multiple companies from one deployment | Company switcher works, data isolation enforced |
| CO-11 | As a company owner, I want to terminate underperforming agents | Agent can be deactivated/removed, work reassigned |
| CO-12 | As a company owner, I want to rollback agent configuration changes if something goes wrong | Config revision history accessible, rollback to any version |
| CO-13 | As a company owner, I want to track what each agent is working on in real-time | Live events, activity feed, issue status updates |
| CO-14 | As a company owner, I want to manage secrets securely for my agents | Secrets encrypted at rest, versioned, company-scoped |

### Persona: Agent Administrator

| ID | Story | Acceptance Criteria |
|---|---|---|
| AA-01 | As an admin, I want to configure agent heartbeat schedules so they work at optimal times | Heartbeat schedule configurable per agent |
| AA-02 | As an admin, I want to assign skills to agents at runtime without retraining | Skills assigned via company skills, agent picks up on next heartbeat |
| AA-03 | As an admin, I want to create issues/tickets and assign them to agents | Issue created, assigned to agent, agent wakes up to work on it |
| AA-04 | As an admin, I want to review agent work products before they ship | Work products visible, approval gate before delivery |
| AA-05 | As an admin, I want to set up scheduled routines for recurring work | Routine created with schedule, variables, linked to agents |
| AA-06 | As an admin, I want to view the full audit log for any issue | Immutable comment thread with timestamps visible |
| AA-07 | As an admin, I want to see budget incidents and cost breakdowns | Budget incident cards, cost dashboard, provider quotas |
| AA-08 | As an admin, I want to manage agent permissions and access levels | Permission grants configurable per agent |
| AA-09 | As an admin, I want to trigger an agent wakeup for urgent tasks | Wakeup request created, agent wakes outside normal schedule |
| AA-10 | As an admin, I want to use a Kanban board to manage issue workflow | KanbanBoard component with drag-and-drop |
| AA-11 | As an admin, I want to manage projects with dedicated workspaces | Project created with workspace, operations logged |
| AA-12 | As an admin, I want to link issues with parent/child/blocking relationships | Issue relations created, dependency tracking |

### Persona: Developer (Self-Hosting / Contributing)

| ID | Story | Acceptance Criteria |
|---|---|---|
| DV-01 | As a developer, I want to set up Paperclip locally with one command | `npx paperclipai onboard --yes` works, embedded Postgres starts |
| DV-02 | As a developer, I want to run the dev server with hot reload | `pnpm dev` starts server + UI with file watching |
| DV-03 | As a developer, I want to run tests before submitting PRs | `pnpm test` runs Vitest, `pnpm test:e2e` runs Playwright |
| DV-04 | As a developer, I want to deploy to production with external Postgres | Configuration points to external DB, server runs |
| DV-05 | As a developer, I want to access the API programmatically | RESTful API at port 3100 with documented endpoints |
| DV-06 | As a developer, I want to use the CLI to manage my instance | CLI commands for onboard, configure, LAN/Tailscale binding |
| DV-07 | As a developer, I want to write database migrations safely | `pnpm db:generate` creates migrations, `pnpm db:migrate` applies |
| DV-08 | As a developer, I want to disable telemetry | Env var `PAPERCLIP_TELEMETRY_DISABLED=1` or config file |

### Persona: Plugin Author

| ID | Story | Acceptance Criteria |
|---|---|---|
| PA-01 | As a plugin author, I want to scaffold a new plugin quickly | `create-paperclip-plugin` generates project structure |
| PA-02 | As a plugin author, I want to create a custom agent adapter | Adapter registers via plugin system, appears in agent creation |
| PA-03 | As a plugin author, I want to add webhook integrations | Plugin webhook registered, receives external events |
| PA-04 | As a plugin author, I want to run background jobs | Plugin job created, executes async |
| PA-05 | As a plugin author, I want to store persistent plugin state | Plugin state table available for key-value storage |
| PA-06 | As a plugin author, I want per-company settings for my plugin | Plugin company settings configurable per company |
| PA-07 | As a plugin author, I want to add custom UI pages | Plugin page renders in PluginPage component |
| PA-08 | As a plugin author, I want to review example plugins | Examples directory available with reference implementations |

---

## 16. Key Flows

### Flow 1: Company Setup

```
1. User runs `npx paperclipai onboard --yes`
2. CLI starts API server at localhost:3100 with embedded PostgreSQL
3. User accesses dashboard in browser
4. User creates a new company (Companies page)
5. User defines company goal (Goals page)
6. Company record created with isolation boundary
```

### Flow 2: Hiring an Agent

```
1. User navigates to Agents → New Agent (NewAgentDialog)
2. Selects adapter type (Claude, Codex, Cursor, etc.)
3. Configures: name, role, instructions, model
4. Sets budget policy (monthly limit)
5. Places in org chart (reporting line)
6. If governance enabled: approval created → human approves
7. Agent activated, API key generated (hashed at rest)
8. Agent begins receiving heartbeats
```

### Flow 3: Heartbeat Execution Cycle

```
1. Cron scheduler triggers agent's heartbeat (cron.ts → heartbeat.ts)
2. Agent wakes with persisted runtime state
3. System checks for:
   a. Assigned issues pending work
   b. Wakeup requests
   c. Routine triggers
4. Agent enters execution workspace
5. Agent performs work (code, research, design, etc.)
6. Work products recorded (issue_work_products)
7. Cost event logged (cost_events)
8. Heartbeat run events recorded (heartbeat_run_events)
9. Agent runtime state persisted for next session
10. Agent sleeps until next heartbeat
```

### Flow 4: Issue Lifecycle

```
1. Issue created (via UI, agent, or API)
2. Labels and relations set (parent/child/blocking)
3. Agent assigned (single-assignee model)
4. Assignment triggers wakeup request (issue-assignment-wakeup.ts)
5. Agent checks out issue (atomic checkout — no double-work)
6. Execution policy evaluated (issue-execution-policy.ts)
7. If approval required: issue approval gate activated
8. Agent works in execution workspace
9. Comments and work products logged (immutable audit trail)
10. Issue completed → status updated
11. Work products available for review
```

### Flow 5: Budget Enforcement

```
1. Agent performs work → cost event recorded
2. Cost aggregated against budget policy
3. If approaching limit:
   a. Throttling activates — agent slowed
   b. Budget incident recorded
4. If limit exceeded:
   a. Hard-stop triggers — agent auto-paused
   b. Budget incident logged
   c. Alert visible in dashboard
5. Human reviews in Costs page
6. Can adjust budget policy or terminate agent
```

### Flow 6: Company Export / Import

```
Export:
1. User navigates to CompanyExport page
2. System packages: org chart, agents, goals, skills, budgets, routines
3. README generated (company-export-readme.ts)
4. Downloadable company template created

Import:
1. User navigates to CompanyImport page
2. Uploads company template
3. System creates new company with full configuration
4. All agents, goals, skills, budgets restored
5. New company runs independently with data isolation
```

### Flow 7: Plugin Installation

```
1. Plugin author publishes plugin (npm or local)
2. Admin navigates to PluginManager page
3. Installs plugin → plugin record created
4. Plugin config set (global + per-company)
5. If adapter plugin: registers via adapter-plugins.json
6. Plugin appears in system, can create entities, jobs, webhooks
7. Plugin UI pages accessible via PluginPage
```

### Flow 8: Governance / Approval Workflow

```
1. Critical action proposed (hire, strategy change, config update)
2. Approval record created (approvals table)
3. Appears in Approvals page with details
4. Reviewers add comments (approval_comments)
5. Human approves or rejects
6. If approved → action executes, config revision saved
7. If rejected → action cancelled, reason logged
8. Config can be rolled back to any previous revision
```

---

## 17. API Surface

Server runs at `http://localhost:3100`. Key endpoint groups:

| Group | Endpoints | Description |
|---|---|---|
| `/agents` | CRUD, config, activate/deactivate | Agent management |
| `/companies` | CRUD, settings, skills, export/import | Company management |
| `/issues` | CRUD, assign, checkout, comments, labels | Issue/ticket management |
| `/goals` | CRUD, sub-goals, project linking | Goal management |
| `/projects` | CRUD, workspaces | Project management |
| `/approvals` | CRUD, approve/reject, comments | Approval workflows |
| `/costs` | Query, aggregate, by-agent, by-provider | Cost reporting |
| `/dashboard` | Aggregated metrics and status | Dashboard data |
| `/activity` | Feed, charts, filtering | Activity tracking |
| `/routines` | CRUD, schedule, variables | Scheduled routines |
| `/secrets` | CRUD, versioning | Secret management |
| `/plugins` | Install, configure, manage | Plugin management |
| `/adapters` | List, status | Adapter information |
| `/execution-workspaces` | CRUD, operations | Workspace management |
| `/health` | Health check | System health |
| `/llms` | LLM-related operations | Model management |
| `/access` | Access control queries | Permission checks |
| `/authz` | Authorization | Auth management |
| `/assets` | Upload, download | Asset management |
| `/instance-settings` | CRUD | Global configuration |

---

## 18. CLI

### Commands

```bash
# Quick start (downloads, installs, configures)
npx paperclipai onboard --yes

# With LAN access (for other devices on network)
npx paperclipai onboard --yes --bind lan

# With Tailscale VPN access
npx paperclipai onboard --yes --bind tailnet

# Edit existing configuration
paperclipai configure
```

### What Onboarding Does

1. Installs dependencies
2. Starts embedded PostgreSQL (no separate DB setup)
3. Runs database migrations
4. Starts API server at `localhost:3100`
5. Opens dashboard in browser

---

## 19. MCP Integration

Paperclip includes a **Model Context Protocol (MCP) server** (`packages/mcp-server/`) that exposes Paperclip capabilities as MCP tools and resources. This enables:

- AI agents to interact with Paperclip programmatically via MCP
- Integration with MCP-compatible clients (Claude Desktop, etc.)
- Standardized tool interface for company management operations

---

## 20. Configuration & Deployment

### Local Development

- Single Node.js process manages embedded PostgreSQL
- Zero configuration needed — `npx paperclipai onboard --yes`
- API server at `localhost:3100`

### Production Deployment

- Point to external PostgreSQL database
- Deploy to any Node.js hosting platform
- Environment variables for configuration

### Key Environment Variables

| Variable | Purpose |
|---|---|
| `PAPERCLIP_TELEMETRY_DISABLED=1` | Disable telemetry |
| `DO_NOT_TRACK=1` | Standard telemetry opt-out |
| `CI=true` | Auto-disables telemetry in CI |

### Telemetry

Anonymous usage telemetry enabled by default. No personal information, issue content, prompts, file paths, or secrets collected. Disable via:
- Environment variables (above)
- Config file: `telemetry.enabled: false`
- Automatic in CI environments

---

## 21. Development Setup

### Requirements

- **Node.js** 20+
- **pnpm** 9.15+

### Commands

```bash
# Clone and install
git clone https://github.com/paperclipai/paperclip.git
cd paperclip
pnpm install

# Development
pnpm dev              # Full dev with watch mode
pnpm dev:once         # One-time build without watching
pnpm dev:server       # Server only

# Build
pnpm build            # Production build

# Type checking
pnpm typecheck        # TypeScript validation

# Testing
pnpm test             # Unit tests (Vitest)
pnpm test:watch       # Watch mode
pnpm test:e2e         # Browser tests (Playwright)

# Database
pnpm db:generate      # Generate migrations
pnpm db:migrate       # Apply migrations
```

### Contributing

- **PR Template**: `.github/PULL_REQUEST_TEMPLATE.md` (required)
- **Sections**: Thinking Path, What Changed, Verification, Risks, Model Used, Checklist
- **Quality Gate**: All tests pass + 5/5 Greptile score
- **Rule**: One PR = one logical change
- **Support**: Discord #dev channel

---

## 22. Roadmap

### Completed

- [x] Plugin system architecture
- [x] OpenClaw agent integration
- [x] Company import/export functionality
- [x] Agent configuration via AGENTS.md
- [x] Skills management system
- [x] Scheduled routines
- [x] Budget controls
- [x] Agent review and approval workflows
- [x] Multi-adapter support (Claude, Codex, Cursor, Gemini, OpenCode, Pi)
- [x] Org chart with hierarchies
- [x] MCP server integration
- [x] CLI onboarding tool

### Planned / In Progress

- [ ] Multiple human users (multi-user support)
- [ ] Cloud/sandbox agents (remote execution)
- [ ] Work artifacts (structured output management)
- [ ] Memory & knowledge systems (persistent agent memory)
- [ ] Work queues (task queue management)
- [ ] Self-organization (agents restructure org chart)
- [ ] Outcome enforcement (goal achievement validation)
- [ ] CEO chat interface (conversational company management)
- [ ] Clipmart marketplace (pre-built company templates)
- [ ] Cloud deployments (managed hosting)
- [ ] Desktop application (Electron wrapper in progress)

---

## 23. Reference Resources

- **Repository**: https://github.com/paperclipai/paperclip
- **Documentation**: https://paperclip.ing/docs
- **Community**: Discord server
- **Plugins**: awesome-paperclip repository
- **Companies Catalog**: https://github.com/paperclipai/companies
- **Desktop App**: https://github.com/aronprins/paperclip-desktop (unofficial)

---

*This document serves as a comprehensive reference for building similar AI agent orchestration functionality. All information sourced from the paperclipai/paperclip repository (MIT License, 2026).*
