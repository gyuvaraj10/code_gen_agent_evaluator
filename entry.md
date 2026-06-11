# Core AI Engine — Framework-Agnostic

## The 5 Universal AI Evaluation Capabilities

```
1. INTENT ALIGNMENT       US/PRD  →  Generated code fulfills intent
2. INSTRUCTION ADHERENCE  Rules.md →  Code follows directives
3. HALLUCINATION CHECK    Project facts → No fabricated references
4. SRP / DESIGN QUALITY   Rubric → Code follows design principles
5. CROSS-FILE REASONING   System  →  Coherent across files
```

These 5 are framework-agnostic. Everything else is framework-specific rubric content.

---

## Core Engine Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  CORE AI EVALUATION ENGINE                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  1. CONTEXT BUILDER                                 │    │
│  │     • Input: project files + PRD + instructions     │    │
│  │     • Output: structured context packs              │    │
│  │     • Handles: chunking, scope mapping, indexing    │    │
│  └─────────────────────────────────────────────────────┘    │
│                          │                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  2. METRIC EXECUTOR (5 universal metrics)           │    │
│  │     • Intent Alignment       (G-Eval)               │    │
│  │     • Instruction Adherence  (G-Eval)               │    │
│  │     • Hallucination          (Faithfulness)         │    │
│  │     • SRP / Design Quality   (G-Eval)               │    │
│  │     • Cross-File Reasoning   (Agentic G-Eval)       │    │
│  └─────────────────────────────────────────────────────┘    │
│                          │                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  3. JUDGE ORCHESTRATOR                              │    │
│  │     • Per-file evaluator                            │    │
│  │     • Per-User-Story evaluator                      │    │
│  │     • Cross-file reasoning agent                    │    │
│  └─────────────────────────────────────────────────────┘    │
│                          │                                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  4. AGGREGATOR                                      │    │
│  │     • Composite scoring                             │    │
│  │     • Confidence intervals                          │    │
│  │     • Critical violation detection                  │    │
│  │     • Verdict generation                            │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
              │
              ▼
   ┌──────────────────────┐
   │  PLUGGABLE INPUTS    │
   │  ─────────────────   │
   │  • rubric.yaml       │ ← framework-specific
   │  • code files        │ ← framework-specific
   │  • PRD/US doc        │ ← project-specific
   │  • instructions.md   │ ← project-specific
   └──────────────────────┘
```

---

## What Stays Constant in the Core

```
✓ The 5 metric definitions
✓ G-Eval prompt scaffolds (criteria parameterized)
✓ Context Builder logic (chunking, scope mapping)
✓ Judge orchestration flow
✓ Aggregation + scoring model
✓ Output JSON schema
✓ Confidence interval methodology
✓ Verdict thresholds
```

---

## What Plugs In Per Framework

```
rubric.yaml (per framework):
  intent_alignment_context:
    framework_idioms:    <path>
    framework_patterns:  <path>
  
  instruction_adherence_directives:
    <parsed from instructions.md>
  
  hallucination_targets:
    - packages_manifest_path
    - api_surface_extractor
  
  srp_rubric:
    violation_signals:  [...]
    compliance_signals: [...]
  
  cross_file_threads:
    - authentication_flow
    - state_management
    - error_handling
```

---

## The 5 Core Metric Prompts (Skeleton)

### Metric 1: Intent Alignment
```
Input:    User Story + ACs + implementing files
Context:  Framework idioms (plugged in)
Output:   Score per US (0-1) + AC-level breakdown
```

### Metric 2: Instruction Adherence
```
Input:    Generated file(s) + instructions.md directives
Context:  Framework-specific calibration notes
Output:   Per-directive PASS/FAIL/PARTIAL + section scores
```

### Metric 3: Hallucination
```
Input:    Generated file + project knowledge graph
Context:  Declared packages, available APIs (plugged in)
Output:   List of fabricated references + score
```

### Metric 4: SRP / Design Quality
```
Input:    Generated file + available services list
Context:  Framework SRP rubric (plugged in)
Output:   SRP score + violation evidence
```

### Metric 5: Cross-File Reasoning
```
Input:    Dependency graph + thread definition
Context:  Framework thread patterns (plugged in)
Output:   Consistency findings + score
```

---

## Build Sequence

```
WEEK 1   Context Builder + project indexer
WEEK 2   Metrics 1, 2, 3 (per-file/per-US, parallelizable)
WEEK 3   Metric 4 (SRP, needs gold set calibration)
WEEK 4   Metric 5 (Cross-file agent — hardest)
WEEK 5   Aggregator + scoring + reporting
WEEK 6   Plug Angular rubric → validate end-to-end
WEEK 7   Plug Spring rubric → validates framework abstraction
```

---

## Tech Stack for the Core

```
Orchestration:    CrewAI or LangGraph
Measurement:      DeepEval (G-Eval, Faithfulness)
Code parsing:     Tree-sitter (universal AST)
Config:           YAML rubrics
Reporting:        Custom JSON + report templates
```

---

## What This Buys You

```
1 core engine
  + Angular plugin   = Angular evaluator
  + React plugin     = React evaluator
  + FastAPI plugin   = FastAPI evaluator
  + Spring plugin    = Spring evaluator
  + .NET plugin      = .NET evaluator
```

**Build the core once. Ship five evaluators.**

---

Want me to draft the **Context Builder spec**, the **5 metric G-Eval definitions**, or the **rubric.yaml schema** next?
