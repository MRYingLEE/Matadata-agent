# Design of a Metadata Agent

![A design of Metadata Agent](./A%20design%20of%20Metadata%20Agent.png)

## Background

This design proposes a metadata-focused agent as an alternative to a more general-purpose assistant pattern. A general agent can answer metadata questions, but it often adds unnecessary latency and prompt overhead for a workload that is narrower, more structured, and more stable than open-ended assistance.

The central argument is simple: metadata discovery does not need the full generality of a broad agent loop on every turn. Most metadata questions are constrained by a catalog that changes slowly and follows consistent schemas. That makes this problem a good candidate for a purpose-built design optimized for predictable latency, bounded prompt size, and grounded answers.

The architecture takes advantage of two practical characteristics of metadata:

- **Metadata changes slowly** — catalog metadata is stable enough that a daily refresh is acceptable.
- **Metadata is highly structured** — both table-level and field-level records follow predictable schemas.

These properties make it practical to optimize for speed in two complementary ways:

- **Local-first retrieval** — keep the catalog and its retrieval representation local, using in-memory access and a local embedding model (see [Table Index](#main-components) and [Derived Field Index](#main-components)).
- **Proactive compact context** — prepare and inject relevant metadata context on every turn, including both first-turn and follow-up questions, using grounded session state rather than replayed raw history (see [Prompt Enrichment Builder](#main-components) and [LRU Memory Design](#lru-memory-design)).

The result is a Metadata Agent that treats the catalog as near-static, structured knowledge and uses that assumption to eliminate redundant retrieval, reduce prompt-building overhead, and improve responsiveness in multi-turn exploration.

## Approach Comparison

The diagrams below contrast a standard chat loop, where the full message and tool-call history is replayed into every prompt, with the proactive compact-context approach used here.

For design review purposes, the important distinction is not just implementation style. It is operational behavior. The standard pattern tends to make cost and latency grow with conversation length, while this design keeps both much more stable by treating retrieval state as a first-class part of the system rather than as text that must be replayed.

### Standard Chat with Tool Calling

Each turn appends the full prior conversation and all raw tool results to the prompt. The context window grows unboundedly across turns.

```mermaid
sequenceDiagram
    participant U as User
    participant LLM
    participant T as Tools

    Note over U,T: Turn 1 — context: question only
    U->>LLM: Q1
    LLM->>T: tool_call
    T-->>LLM: tool_result (full payload)
    LLM-->>U: Answer 1

    Note over U,T: Turn 2 — context: Q1 + tool_call + tool_result + A1
    U->>LLM: Q2
    LLM->>T: tool_call
    T-->>LLM: tool_result (full payload)
    LLM-->>U: Answer 2

    Note over U,T: Turn 3 — context: all prior turns + all tool results
    U->>LLM: Q3
    LLM->>T: tool_call
    T-->>LLM: tool_result (full payload)
    LLM-->>U: Answer 3
```

### Proactive Compact Context (This Design)

Each turn builds the prompt from the current question, a bounded compact session summary, relevant LRU entries, and only the freshest tool results. Prior raw tool payloads are never replayed.

```mermaid
sequenceDiagram
    participant U as User
    participant O as Orchestrator
    participant T as Tools
    participant LRU as LRU Memory
    participant LLM

    Note over U,LLM: Turn 1 — context: Q1 + fresh results
    U->>O: Q1
    O->>T: search
    T-->>O: results
    O->>LRU: update LRU + compact summary
    O->>LLM: prompt with results
    LLM-->>O: Answer 1
    O-->>U: Answer 1

    Note over U,LLM: Turn 2 — context: Q2 + compact session state (bounded)
    U->>O: Q2
    O->>LRU: load compact context
    LRU-->>O: compact_summary + relevant LRU entries
    O->>T: search only if LRU insufficient
    T-->>O: new results (if any)
    O->>LRU: update LRU + compact summary
    O->>LLM: prompt with compact context
    LLM-->>O: Answer 2
    O-->>U: Answer 2

    Note over U,LLM: Turn 3 — context: Q3 + compact session state (still bounded)
    U->>O: Q3
    O->>LRU: load compact context
    LRU-->>O: compact_summary + relevant LRU entries
    O->>LLM: prompt with compact context
    LLM-->>O: Answer 3
    O-->>U: Answer 3
```

The key difference is that the standard approach accumulates raw history, while the proactive approach maintains a fixed-size LRU and a rolling compact session summary derived from grounded retrieval results. This keeps prompt size predictable regardless of conversation length.


## Purpose

Design a multi-turn metadata agent on top of a local catalog source.

The goal is not to build a universally capable assistant. The goal is to build the fastest reliable path for answering metadata questions over a known catalog.

The agent should:

- answer questions about data tables and fields,
- use local retrieval first,
- expose a small tool interface,
- keep recent catalog context in LRU memory,
- avoid replaying full tool history into prompts,
- generate answers from only relevant retrieved context.

## Conceptual Foundations

The design assumes:

- a locally available catalog source,
- retrieval at both the table and field levels,
- question parsing and filter extraction,
- field data linked to its parent table.

These assumptions are intentionally strong. They are what make the proposed optimization strategy defensible. If the catalog were highly dynamic, weakly structured, or primarily remote, this design would be less compelling. Given the stated environment, however, the design aligns well with the problem shape.

## Core Principles

- **Local-first** retrieval
- **Two-layer discovery** for tables and fields
- **Always-on working memory** with LRU
- **Thin tool contracts** with structured JSON
- **Prompt efficiency** using only current relevant context
- **Extensible orchestration** for future live MCP routing

Taken together, these principles optimize for a specific outcome: fast, grounded answers in repeated metadata exploration workflows, without paying the full cost of a general chat stack on every turn.

## Conceptual Data Model

```mermaid
erDiagram
    DATA_TABLE ||--o{ DATA_FIELD : contains

    DATA_TABLE {
        string table_id
        string name
        string identifier
    }

    DATA_FIELD {
        string field_id
        string table_id
        string name
        string identifier
    }
```

## Main Architecture

```mermaid
flowchart LR
    U[User] --> O[Chat Orchestrator]
    O --> I[Intent + Filter Parser]
    I --> TR[Tool Router]
    TR --> AT[Table Tools]
    TR --> CT[Field Tools]
    AT --> AI[Table Index]
    CT --> DI[Derived Field Index]
    AI --> CS[Catalog Source]
    DI --> CS
    AT --> O
    CT --> O
    O --> LRU[Session LRU Memory]
    O --> PE[Prompt Enrichment Builder]
    LRU --> PE
    PE --> G[Response Generation]
    G --> U
```

### Main Components

- **Chat Orchestrator**: runs each turn, loads session state, calls tools, builds prompt context, and returns the answer.
- **Intent and Filter Parser**: identifies whether the user is asking about tables, fields, or both, and extracts filters.
- **Tool Router**: decides whether the turn needs table search, field search, or both, and dispatches the corresponding tool calls.
- **Table Tools and Field Tools**: provide thin structured interfaces over table and field retrieval so the orchestrator receives compact JSON results rather than raw catalog payloads.
- **Table Index**: supports hybrid retrieval over catalog tables.
- **Derived Field Index**: indexes flattened field records linked to their parent tables.
- **Session LRU Memory**: stores recently used grounded tables and fields across turns, along with a compact session summary.
- **Prompt Enrichment Builder**: assembles compact prompt context from the current tool results and the current session state.

This separation of responsibilities is deliberate. It keeps retrieval, session state, and generation cleanly decoupled, which improves both latency reasoning and future extensibility. In particular, it allows live integrations or alternate retrieval backends to be added later without changing the core prompt strategy.

## LRU Memory Design

The LRU memory supports follow-up questions without replaying full prior tool outputs.

This is one of the main design choices that makes the system review-worthy. In a standard chat pattern, follow-up turns become more expensive simply because history grows. Here, recent grounded state is preserved in a compact operational form, so the system can answer follow-up questions using structured cached context rather than reprocessing an ever-longer transcript.

- Table LRU capacity: `20`
- Field LRU capacity: `200`
- If a field is kept, its parent table must also remain available.
- A `compact_session_summary` is maintained alongside the LRU entries to capture a brief rolling summary of grounded findings from prior turns. It serves as lightweight prompt context without replaying full tool history.
- The summary is supportive context only. Factual answers must remain grounded in either current tool results or retained LRU entries.

This grounding rule is important for review. The design does not trade speed for weaker answer discipline. It reduces latency by changing what is retained and replayed, while still requiring answers to be anchored in structured retrieval results.

```mermaid
classDiagram
    class SessionState {
        session_id
        table_lru
        field_lru
        compact_session_summary
    }

    class TableLRUEntry {
        table_id
        name
        identifier
    }

    class FieldLRUEntry {
        field_id
        table_id
        name
    }

    SessionState --> TableLRUEntry
    SessionState --> FieldLRUEntry
```

```mermaid
flowchart TD
    R[Tool returns tables/fields] --> A{Contains tables?}
    A -->|Yes| B[Refresh table LRU entries]
    A -->|Yes or No| C{Contains fields?}
    C -->|Yes| D[Refresh field LRU entries]
    D --> E[Refresh parent tables in table LRU]
    B --> F[Evict least recent eligible tables]
    E --> F
    F --> G[Persist updated session state]
    C -->|No| G
```
### Turn-Level Decision Flow

```mermaid
flowchart TD
    Q[New user question] --> P[Parse intent and references]
    P --> R{Can current grounded session state answer directly?}
    R -->|Yes, enough grounded context| E[Build prompt from session state + question]
    R -->|No| D{Need table search or field search?}
    D -->|Table| A[Call search_data_tables]
    D -->|Field| B[Call search_data_fields]
    D -->|Mixed| C[Call both in sequence]
    A --> U[Update LRU]
    B --> U
    C --> U
    U --> E
    E --> G[Generate answer]
```

## Prompt Strategy

Each generation step should use only:

- the current user message,
- the compact session summary when needed for continuity or disambiguation,
- relevant retained LRU entries,
- current tool results.

The compact session summary should not introduce facts that cannot be traced back to retained LRU entries or current retrieval outputs.

This prompt strategy is intentionally narrow. That constraint is a strength, not a limitation: it reduces prompt noise, keeps the model focused on relevant catalog evidence, and makes behavior easier to reason about during review.

## Tradeoffs and Non-Goals

This design makes a deliberate tradeoff: it gives up some of the flexibility of a general-purpose assistant in exchange for faster, more predictable metadata discovery. That tradeoff is appropriate here because the target workload is narrow, structured, and backed by a catalog that changes slowly.

The main tradeoffs are:

- the agent is optimized for metadata questions, not broad open-ended problem solving,
- the design depends on a high-quality local catalog and retrieval layer,
- compact prompt construction improves speed, but only because the system retains structured state outside the raw transcript.

The main non-goals are:

- replacing a general-purpose assistant for arbitrary user tasks,
- handling rapidly changing source metadata in real time,
- preserving full conversational history as the primary memory mechanism,
- designing the final live integration layer for future MCP-backed systems.

## Summary

End-to-end chat latency is roughly proportional to both the cost per turn and the number of turns that require tool calls. This design reduces both at the same time.

- **Lower cost per turn** — local-first retrieval with an in-memory index and a local embedding model eliminates round-trips to remote services on most turns. Prompt size stays predictable because the system uses a compact session summary and bounded LRU state instead of replaying full tool history.
- **Fewer tool-calling turns** — proactive LRU memory means follow-up questions can often be answered directly from previously grounded cached context, skipping retrieval entirely.

Together, these properties keep the agent responsive across multi-turn conversations without sacrificing answer quality.

From a design-review perspective, the proposal is strong because it matches the architecture to the problem. It does not attempt to solve metadata discovery with a fully general agent loop and then optimize around the consequences. Instead, it starts from the structure and stability of the catalog, then builds a narrower system whose performance characteristics are predictable and whose grounding rules remain explicit.

In short, the design earns its complexity: the LRU memory, compact session summary, and two-layer retrieval model are not incidental features, but the mechanism by which the system achieves lower latency, lower prompt cost, and better multi-turn usability.

## Note

No source code is publicly available.
