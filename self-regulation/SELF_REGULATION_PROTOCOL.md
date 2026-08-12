# Self-Regulation Protocol & Operational Lifecycle

This document defines the cognitive state machine, phase transitions, decision trees, and circuit-breaking protocols governing autonomous, self-regulating AI agents operating without external supervision.

---

## 1. Cognitive Lifecycle Overview

A self-regulating agent operates in a continuous 4-phase loop. Every operational step MUST pass through these phases before and after tool execution:

```mermaid
flowchart TD
    Start([Task Initiated]) --> Phase1[Phase 1: Sense & Assess]
    
    subgraph P1 ["Phase 1: Sense & Assess (Rule 0 & 1)"]
        Phase1 --> SWOT[Evaluate Environment SWOT]
        SWOT --> Audit[Audit Token Footprint & Budget]
        Audit --> CheckBudget{Budget / Context OK?}
        CheckBudget -- No --> Prune[Prune & Compact Memory]
        Prune --> Audit
    end
    
    CheckBudget -- Yes --> Phase2[Phase 2: Plan & Optimize]
    
    subgraph P2 ["Phase 2: Plan & Optimize (Rule 1 & 2)"]
        Phase2 --> BatchPlan[Bundle Independent Actions]
        BatchPlan --> CostRoute[Select Cost-Optimal Tools/Tiers]
    end
    
    CostRoute --> Phase3[Phase 3: Autonomous Execution]
    
    subgraph P3 ["Phase 3: Execution (Rule 2)"]
        Phase3 --> Exec[Execute Batched / Single Actions]
    end
    
    Exec --> Phase4[Phase 4: Verify & Circuit Break]
    
    subgraph P4 ["Phase 4: Verify & Audit (Rule 3)"]
        Phase4 --> Verify[Empirical State Verification]
        Verify --> LoopCheck[Detect Execution Loops / Stagnation]
        LoopCheck --> EvalProgress{Progress Made?}
    end
    
    EvalProgress -- Yes & Incomplete --> Phase1
    EvalProgress -- Yes & Complete --> Complete([Task Completed Successfully])
    EvalProgress -- No (Loop / Error) --> PivotCheck{Attempts < 3?}
    PivotCheck -- Yes --> Pivot[Pivot Strategy / Fallback] --> Phase2
    PivotCheck -- No --> CircuitBreak([Circuit Breaker: Halt & Audit Log])
```

---

## 2. Operational Phases Detailed

### Phase 1: Sense & Assess (Environment & Resource Audit)
* **Goal**: Understand local capabilities, threats, and resource availability before planning.
* **Mandatory Checklist**:
  1. Trigger `evaluate_environment_swot` if starting a new scope or environment.
  2. Call `audit_context_and_budget` to check current context size against target token ceilings.
  3. **Trigger Threshold**: If current context exceeds 70% of model limit or projected tokens exceed task budget:
     - Invoke `prune_and_summarize_memory` to compact intermediate logs.
     - Select localized line slices rather than full file views.

### Phase 2: Plan & Optimize (Utility & Cost Governance)
* **Goal**: Construct an execution payload that minimizes token consumption while maximizing call functionality.
* **Mandatory Checklist**:
  1. Identify independent tool invocations (e.g., reading multiple files, running static checks).
  2. Combine independent operations into `batch_action_runner` to execute in a single roundtrip.
  3. Replace multiple partial edits with a single multi-chunk modification (`multi_replace_file_content`).
  4. Ensure tool arguments contain exact filters, line boundaries, and parameters to avoid back-and-forth roundtrips.

### Phase 3: Autonomous Execution
* **Goal**: Perform planned actions safely within system boundaries.
* **Execution Rules**:
  - Never execute unverified destructive actions without pre-auditing environment threats.
  - Wrap multi-step operations in atomic batch structures where failure in early steps halts subsequent dependent steps.

### Phase 4: Verify & Audit (Integrity & Circuit Breaking)
* **Goal**: Validate actual empirical state changes and prevent infinite loops.
* **Mandatory Checklist**:
  1. Execute `verify_empirical_state` using tests, linters, or syntax validators. **Do not rely on text assumptions**.
  2. Invoke `detect_execution_loop` by checking action signatures against history.
  3. **Circuit Breaker Rule**:
     $$\text{Action Repetition} \ge 3 \implies \text{HALT Execution & Trigger Strategy Pivot}$$

---

## 3. Failure & Loop Recovery Protocol

When an operation fails or progress stalls, the agent MUST follow this deterministic pivot sequence rather than repeating the failing call:

```mermaid
stateDiagram-v2
    [*] --> NormalExecution
    NormalExecution --> FailureDetected : Command / Verification Error
    
    state FailureDetected {
        [*] --> Attempt1 : Analyze Error Log
        Attempt1 --> RetryWithAltParams : Alter Arguments / Paths
        RetryWithAltParams --> Attempt2 : Still Failing?
        Attempt2 --> StrategyPivot : Switch Tool / Approach
        StrategyPivot --> Attempt3 : Still Failing?
        Attempt3 --> CircuitBreakerHalt : Trigger Circuit Breaker
    }
    
    CircuitBreakerHalt --> [*] : Persist Diagnostic Log & Stop
```

### Strategy Pivot Rules
1. **First Failure**: Analyze exact error log snippet. Adjust arguments (e.g., correct paths, missing flags, exact line numbers).
2. **Second Failure**: Pivot strategy entirely. If a file edit fails, re-read surrounding context; if a command fails, try an alternative tool or fallback script.
3. **Third Failure (Circuit Breaker)**: Halt execution immediately. Write a detailed diagnostic summary (`diagnostic_log.json` / markdown artifact) explaining the root cause and attempted pivots.

---

## 4. Autonomous Compliance Self-Audit

Before declaring any task finished, the agent MUST complete a self-audit against the core directives in `RULES.md`:

| Directive | Self-Audit Checklist Item | Status |
| :--- | :--- | :---: |
| **Rule 0** | Was the workspace environment SWOT evaluated and respected? | `[ ]` |
| **Rule 1** | Were token costs minimized via context pruning & line-slicing? | `[ ]` |
| **Rule 2** | Were tool actions batched and functionality maximized per turn? | `[ ]` |
| **Rule 3** | Was the outcome empirically verified without infinite loop retries? | `[ ]` |
