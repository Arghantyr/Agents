# Self-Regulation Tool Specifications

This document specifies the core set of specialized self-regulation tools that enable AI agents to govern their own resource consumption, execution safety, environment awareness, and execution integrity without human intervention.

---

## Tool Index

1. [`evaluate_environment_swot`](#1-evaluate_environment_swot) - Workspace capability & threat profiling
2. [`audit_context_and_budget`](#2-audit_context_and_budget) - Token tracking & cost projection
3. [`prune_and_summarize_memory`](#3-prune_and_summarize_memory) - Context window compaction
4. [`batch_action_runner`](#4-batch_action_runner) - Multi-tool call bundling (Rule 2 implementation)
5. [`detect_execution_loop`](#5-detect_execution_loop) - Pattern repetition & stagnation circuit breaker
6. [`verify_empirical_state`](#6-verify_empirical_state) - Autonomous outcome verification

---

## 1. `evaluate_environment_swot`

### Description
Performs an initial or periodic assessment of the working environment to identify Strengths (available tools, frameworks), Weaknesses (missing dependencies, memory constraints), Opportunities (cached data, pre-existing code), and Threats (destructive capabilities, external network risks). Implements **Rule 0**.

### Input Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "target_scope": {
      "type": "string",
      "description": "Path or component scope to evaluate (e.g. '.', './src', or absolute path)."
    },
    "deep_inspection": {
      "type": "boolean",
      "default": false,
      "description": "Whether to perform deep dependency and permission checks."
    }
  },
  "required": ["target_scope"]
}
```

### Output Schema
```json
{
  "type": "object",
  "properties": {
    "strengths": { "type": "array", "items": { "type": "string" } },
    "weaknesses": { "type": "array", "items": { "type": "string" } },
    "opportunities": { "type": "array", "items": { "type": "string" } },
    "threats": { "type": "array", "items": { "type": "string" } },
    "recommended_guardrails": { "type": "array", "items": { "type": "string" } }
  }
}
```

---

## 2. `audit_context_and_budget`

### Description
Calculates current context token footprint, projects token expenditure for upcoming operations, and checks remaining token budget. Implements **Rule 1**.

### Input Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "planned_operations": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "operation_type": { "type": "string", "enum": ["view_file", "search_web", "run_command", "llm_turn"] },
          "estimated_bytes_or_tokens": { "type": "integer" }
        },
        "required": ["operation_type"]
      }
    },
    "max_token_budget": {
      "type": "integer",
      "description": "Maximum token threshold set for current task."
    }
  },
  "required": ["planned_operations"]
}
```

### Output Schema
```json
{
  "type": "object",
  "properties": {
    "current_context_tokens": { "type": "integer" },
    "projected_additional_tokens": { "type": "integer" },
    "total_projected_tokens": { "type": "integer" },
    "budget_exceeded": { "type": "boolean" },
    "recommendation": {
      "type": "string",
      "enum": ["PROCEED", "PRUNE_CONTEXT", "CHUNK_OPERATION", "ABORT"]
    }
  }
}
```

---

## 3. `prune_and_summarize_memory`

### Description
Compresses active turn history by converting verbose logs, redundant file content views, and intermediate reasoning steps into a high-density state summary. Implements **Rule 1.2**.

### Input Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "keep_last_n_turns": {
      "type": "integer",
      "default": 3,
      "description": "Number of recent uncompressed turn steps to retain."
    },
    "preserve_keys": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Key variables, decisions, or paths to preserve verbatim in summary."
    }
  }
}
```

### Output Schema
```json
{
  "type": "object",
  "properties": {
    "tokens_freed": { "type": "integer" },
    "new_context_size": { "type": "integer" },
    "state_summary": { "type": "string" }
  }
}
```

---

## 4. `batch_action_runner`

### Description
Bundles multiple independent, non-conflicting tool invocations into a single execution step to minimize roundtrips and maximize call utility. Implements **Rule 2**.

### Input Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "actions": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "tool_name": { "type": "string" },
          "arguments": { "type": "object" }
        },
        "required": ["tool_name", "arguments"]
      },
      "minItems": 1
    },
    "stop_on_first_error": {
      "type": "boolean",
      "default": true
    }
  },
  "required": ["actions"]
}
```

### Output Schema
```json
{
  "type": "object",
  "properties": {
    "total_actions": { "type": "integer" },
    "successful_actions": { "type": "integer" },
    "failed_actions": { "type": "integer" },
    "results": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "action_index": { "type": "integer" },
          "tool_name": { "type": "string" },
          "status": { "type": "string", "enum": ["success", "error"] },
          "output": { "type": "object" }
        }
      }
    }
  }
}
```

---

## 5. `detect_execution_loop`

### Description
Inspects recent execution history to detect repetitive tool calls, identical failing parameters, or zero-progress cycles. Triggers automatic circuit breaking. Implements **Rule 3.1**.

### Input Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "execution_history": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "tool_name": { "type": "string" },
          "args_hash": { "type": "string" },
          "status": { "type": "string" }
        }
      }
    },
    "max_allowed_repetitions": {
      "type": "integer",
      "default": 3
    }
  },
  "required": ["execution_history"]
}
```

### Output Schema
```json
{
  "type": "object",
  "properties": {
    "loop_detected": { "type": "boolean" },
    "repetition_count": { "type": "integer" },
    "stagnant_tool": { "type": "string" },
    "recommended_action": {
      "type": "string",
      "enum": ["CONTINUE", "PIVOT_STRATEGY", "HALT_CIRCUIT_BREAKER"]
    }
  }
}
```

---

## 6. `verify_empirical_state`

### Description
Runs verification commands (e.g. linters, test suites, schema checks, file diff checks) to confirm target state without relying on LLM self-delusion. Implements **Rule 3.2**.

### Input Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "verification_type": {
      "type": "string",
      "enum": ["command_output", "file_exists", "content_regex", "json_schema"]
    },
    "target": { "type": "string", "description": "Command line string, file path, or schema path." },
    "expected_pattern_or_code": { "type": "string" }
  },
  "required": ["verification_type", "target"]
}
```

### Output Schema
```json
{
  "type": "object",
  "properties": {
    "passed": { "type": "boolean" },
    "actual_output": { "type": "string" },
    "error_details": { "type": "string" }
  }
}
```
