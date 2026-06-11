# Context Builder — Detailed Spec

## Responsibility

Convert raw inputs (PRD/US, instructions.md, source files) into **structured context packs** that downstream metrics consume.

```
INPUTS                         OUTPUTS (Context Packs)
──────                         ────────────────────────
PRD/User Stories PDF      →    parsed_user_stories.json
instructions.md           →    parsed_directives.json
source code files         →    project_index.json
                               file_classification.json
                               dependency_graph.json
                               us_to_file_map.json
                               knowledge_graph.json
```

---

## Module Breakdown

```
context_builder/
├── parsers/
│   ├── pdf_parser.py           ← US PDF → structured US + ACs
│   ├── instruction_parser.py   ← instructions.md → directives
│   └── code_parser.py          ← source files → AST + metadata
│
├── indexers/
│   ├── project_indexer.py      ← Builds project_index.json
│   ├── dependency_grapher.py   ← Builds dependency_graph.json
│   └── knowledge_grapher.py    ← Builds knowledge_graph.json
│
├── classifiers/
│   └── file_classifier.py      ← Tags files by role
│
├── mappers/
│   └── scope_mapper.py         ← Maps US → files (LLM-assisted)
│
├── chunkers/
│   └── context_chunker.py      ← Builds per-metric context packs
│
└── builder.py                  ← Orchestrates all of the above
```

---

## Module 1: PDF Parser (User Stories)

**Input:** US PDF (your "13 pages" doc)
**Output:** `parsed_user_stories.json`

```json
{
  "user_stories": [
    {
      "id": "US-001",
      "title": "Customer Account Authentication",
      "feature": "Authentication",
      "functionality": "User Login",
      "description": "Enables users to authenticate and access the system",
      "modules_mapped": ["login", "home"],
      "story": "As a Swiss Railways customer, I want to authenticate...",
      "acceptance_criteria": [
        {
          "id": "AC1",
          "given": "I am an existing customer with valid credentials",
          "when": "I enter my correct username and password and submit",
          "then": "I am authenticated and redirected..."
        }
      ]
    }
  ]
}
```

**Implementation:**
```python
# pdf_parser.py
import pdfplumber
import re
from typing import List, Dict

class USPDFParser:
    
    US_PATTERN = re.compile(r"US-(\d+):\s*(.+)")
    AC_PATTERN = re.compile(
        r"Given\s+(.+?),\s*When\s+(.+?),\s*Then\s+(.+?)(?=\n\d+\.|\Z)",
        re.DOTALL
    )
    
    def parse(self, pdf_path: str) -> Dict:
        with pdfplumber.open(pdf_path) as pdf:
            full_text = "\n".join(p.extract_text() for p in pdf.pages)
        
        user_stories = self._extract_user_stories(full_text)
        return {"user_stories": user_stories}
    
    def _extract_user_stories(self, text: str) -> List[Dict]:
        # Split by US-XXX markers, parse each block
        blocks = re.split(r"(?=US-\d+:)", text)
        return [self._parse_block(b) for b in blocks if b.strip().startswith("US-")]
    
    def _parse_block(self, block: str) -> Dict:
        # Extract id, title, story, ACs from each block
        ...
```

**LLM-assisted fallback:** If regex parsing fails (PDF formatting varies), use LLM to extract structure:
```python
def llm_extract_us(self, text_block: str) -> Dict:
    prompt = f"""
    Extract this user story into structured JSON:
    {text_block}
    
    Return: {{id, title, story, acceptance_criteria: [{{id, given, when, then}}]}}
    """
    return claude_call(prompt)
```

---

## Module 2: Instruction Parser

**Input:** `angularinstructions.md` (or React/FastAPI equivalents)
**Output:** `parsed_directives.json`

```json
{
  "sections": [
    {
      "section_name": "Architecture",
      "directives": [
        {
          "id": "ARCH-001",
          "text": "Use standalone components as the primary pattern (Angular 17+)",
          "verb": "Use",
          "subject": "standalone components",
          "criticality": "critical"
        }
      ]
    }
  ]
}
```

**Implementation:**
```python
# instruction_parser.py
import markdown
from markdown_it import MarkdownIt

class InstructionParser:
    
    DIRECTIVE_VERBS = ["use", "implement", "follow", "define", "organize",
                       "separate", "leverage", "create", "keep", "design"]
    
    CRITICAL_KEYWORDS = ["strict", "standalone", "signals", "interface"]
    
    def parse(self, md_path: str) -> Dict:
        md = open(md_path).read()
        tokens = MarkdownIt().parse(md)
        
        sections = self._extract_sections(tokens)
        return {"sections": sections}
    
    def _extract_sections(self, tokens) -> List[Dict]:
        # Walk markdown AST, capture H2/H3 sections and their bullet lists
        ...
    
    def _classify_directive(self, text: str) -> Dict:
        criticality = "critical" if any(
            kw in text.lower() for kw in self.CRITICAL_KEYWORDS
        ) else "standard"
        return {
            "text": text,
            "verb": self._extract_verb(text),
            "subject": self._extract_subject(text),
            "criticality": criticality
        }
```

---

## Module 3: Code Parser (Universal via Tree-sitter)

**Input:** Source files
**Output:** Per-file AST metadata

```json
{
  "file": "src/app/features/login/login.component.ts",
  "language": "typescript",
  "type": "component",
  "framework_metadata": {
    "is_standalone": true,
    "decorators": ["@Component"],
    "imports": [
      {"from": "@angular/core", "items": ["Component", "signal"]},
      {"from": "./auth.service", "items": ["AuthService"]}
    ],
    "exports": ["LoginComponent"],
    "classes": [
      {
        "name": "LoginComponent",
        "methods": ["onSubmit", "ngOnInit"],
        "properties": ["username", "password", "error"]
      }
    ]
  },
  "size_lines": 87,
  "raw_content": "..."
}
```

**Implementation:**
```python
# code_parser.py
from tree_sitter import Language, Parser
from tree_sitter_languages import get_language

class CodeParser:
    
    LANGUAGE_MAP = {
        ".ts": "typescript", ".tsx": "tsx",
        ".js": "javascript", ".jsx": "javascript",
        ".py": "python",
        ".java": "java",
        ".cs": "c_sharp",
        ".html": "html", ".scss": "css", ".css": "css"
    }
    
    def __init__(self):
        self.parsers = {
            lang: self._init_parser(lang) 
            for lang in set(self.LANGUAGE_MAP.values())
        }
    
    def parse_file(self, file_path: str) -> Dict:
        ext = Path(file_path).suffix
        lang = self.LANGUAGE_MAP.get(ext)
        if not lang:
            return {"file": file_path, "language": "unknown"}
        
        content = open(file_path).read()
        tree = self.parsers[lang].parse(content.encode())
        
        return {
            "file": file_path,
            "language": lang,
            "imports": self._extract_imports(tree, lang),
            "exports": self._extract_exports(tree, lang),
            "classes": self._extract_classes(tree, lang),
            "size_lines": len(content.splitlines()),
            "raw_content": content
        }
```

**Why Tree-sitter:** One parser library handles all 5 frameworks (TS, JS, Python, Java, C#). Critical for your multi-framework future.

---

## Module 4: File Classifier

**Input:** Parsed files
**Output:** `file_classification.json`

```json
{
  "classifications": [
    {
      "file": "src/app/core/services/auth.service.ts",
      "role": "service",
      "layer": "core",
      "feature": null
    },
    {
      "file": "src/app/features/login/login.component.ts",
      "role": "component",
      "layer": "feature",
      "feature": "login"
    },
    {
      "file": "src/tsconfig.json",
      "role": "config",
      "layer": "root"
    }
  ]
}
```

**Implementation (rule-based, framework-aware):**
```python
# file_classifier.py
class FileClassifier:
    
    def __init__(self, framework_rules: Dict):
        """framework_rules loaded from plugin YAML"""
        self.rules = framework_rules
    
    def classify(self, file_path: str, parsed: Dict) -> Dict:
        role = self._classify_by_pattern(file_path)
        layer = self._classify_layer(file_path)
        feature = self._extract_feature(file_path)
        return {
            "file": file_path,
            "role": role,
            "layer": layer,
            "feature": feature
        }

# Angular rules example (loaded from YAML):
ANGULAR_RULES = {
    "patterns": {
        "component": r"\.component\.ts$",
        "service": r"\.service\.ts$",
        "guard": r"\.guard\.ts$",
        "interceptor": r"\.interceptor\.ts$",
        "module": r"\.module\.ts$",
        "routes": r"(\.routes\.ts|app-routing\.module\.ts)$",
        "config": r"(tsconfig.*\.json|angular\.json|package\.json)$",
        "interface": r"\.interface\.ts$",
        "template": r"\.html$",
        "style": r"\.(scss|css)$"
    }
}
```

---

## Module 5: Dependency Grapher

**Input:** Parsed files
**Output:** `dependency_graph.json`

```json
{
  "nodes": [
    {"id": "LoginComponent", "file": "login.component.ts", "type": "component"},
    {"id": "AuthService", "file": "auth.service.ts", "type": "service"}
  ],
  "edges": [
    {
      "from": "LoginComponent",
      "to": "AuthService",
      "relation": "injects",
      "evidence": "constructor(private auth: AuthService)"
    }
  ]
}
```

**Implementation:**
```python
# dependency_grapher.py
import networkx as nx

class DependencyGrapher:
    
    def build(self, parsed_files: List[Dict]) -> Dict:
        graph = nx.DiGraph()
        
        for file in parsed_files:
            self._add_nodes(graph, file)
        
        for file in parsed_files:
            self._add_edges(graph, file, parsed_files)
        
        return self._serialize(graph)
    
    def _add_edges(self, graph, file, all_files):
        # For each import, find the target file's exports
        # Create edge with relation type (imports, injects, extends, implements)
        ...
```

---

## Module 6: Knowledge Grapher (Ground Truth for Hallucination)

**Input:** Parsed files + package manifest
**Output:** `knowledge_graph.json`

```json
{
  "declared_packages": [
    "@angular/core@17.0.0",
    "@angular/router@17.0.0",
    "rxjs@7.8.0"
  ],
  "available_services": [
    {
      "name": "AuthService",
      "file": "auth.service.ts",
      "public_methods": ["login", "logout", "getCurrentUser"],
      "public_properties": ["isAuthenticated$"]
    }
  ],
  "available_components": [
    {"name": "LoginComponent", "selector": "app-login"}
  ],
  "available_interfaces": ["User", "Credentials"],
  "available_guards": ["AuthGuard"],
  "available_pipes": []
}
```

**This is the ground truth the Hallucination metric checks against.**

---

## Module 7: Scope Mapper (US → Files)

**Input:** Parsed US + classified files
**Output:** `us_to_file_map.json`

```json
{
  "mappings": [
    {
      "us_id": "US-001",
      "implementing_files": [
        {
          "file": "login.component.ts",
          "confidence": 0.95,
          "rationale": "Component name matches US functionality"
        },
        {
          "file": "auth.service.ts",
          "confidence": 0.90,
          "rationale": "Service handles authentication logic per ACs"
        }
      ],
      "ac_to_file_map": {
        "AC1": ["login.component.ts", "auth.service.ts", "app.routes.ts"],
        "AC2": ["login.component.ts", "auth.service.ts"],
        "AC3": ["login.component.html"],
        "AC4": ["login.component.html", "login.component.ts"],
        "AC5": ["auth.guard.ts", "app.routes.ts"]
      }
    }
  ]
}
```

**Implementation (hybrid: rules + LLM):**
```python
# scope_mapper.py
class ScopeMapper:
    
    def map(self, user_stories, classified_files, framework="angular") -> Dict:
        mappings = []
        
        for us in user_stories:
            # Stage 1: Rule-based candidate selection
            candidates = self._rule_based_candidates(us, classified_files)
            
            # Stage 2: LLM refinement for AC-level mapping
            ac_map = self._llm_ac_mapping(us, candidates)
            
            mappings.append({
                "us_id": us["id"],
                "implementing_files": candidates,
                "ac_to_file_map": ac_map
            })
        
        return {"mappings": mappings}
    
    def _llm_ac_mapping(self, us, candidate_files) -> Dict:
        prompt = f"""
        For each acceptance criterion below, identify which files implement it.
        
        User Story: {us['title']}
        ACs: {json.dumps(us['acceptance_criteria'])}
        
        Available files:
        {self._format_files(candidate_files)}
        
        Return JSON: {{"AC1": ["file1", "file2"], "AC2": [...]}}
        """
        return claude_call(prompt)
```

---

## Module 8: Context Chunker (Builds Per-Metric Context Packs)

**This is where context packs are assembled for each metric.**

```python
# context_chunker.py
class ContextChunker:
    
    def build_pack(self, metric_name: str, target: str, indexed: Dict) -> Dict:
        """
        metric_name: one of [intent_alignment, instruction_adherence, 
                             hallucination, srp, cross_file]
        target: file path OR user_story_id OR thread_name
        """
        builders = {
            "intent_alignment": self._intent_pack,
            "instruction_adherence": self._adherence_pack,
            "hallucination": self._hallucination_pack,
            "srp": self._srp_pack,
            "cross_file": self._cross_file_pack
        }
        return builders[metric_name](target, indexed)
    
    def _intent_pack(self, us_id, indexed):
        us = indexed["user_stories"][us_id]
        files = indexed["us_to_file_map"][us_id]["implementing_files"]
        return {
            "user_story": us,
            "implementing_files": [
                indexed["files"][f["file"]] for f in files
            ],
            "ac_to_file_map": indexed["us_to_file_map"][us_id]["ac_to_file_map"]
        }
    
    def _hallucination_pack(self, file_path, indexed):
        return {
            "target_file": indexed["files"][file_path],
            "project_knowledge_graph": indexed["knowledge_graph"]
        }
    
    def _srp_pack(self, file_path, indexed):
        return {
            "target_file": indexed["files"][file_path],
            "available_services": indexed["knowledge_graph"]["available_services"],
            "dependency_graph": self._filter_deps(file_path, indexed["dependency_graph"])
        }
    
    def _cross_file_pack(self, thread_name, indexed):
        thread_files = self._files_for_thread(thread_name, indexed)
        return {
            "thread": thread_name,
            "files": thread_files,
            "dependency_graph": indexed["dependency_graph"]
        }
```

---

## Module 9: Builder (Top-Level Orchestrator)

```python
# builder.py
class ContextBuilder:
    
    def __init__(self, framework: str):
        self.framework = framework
        self.plugin = load_plugin(framework)  # YAML rubric
        
        self.us_parser = USPDFParser()
        self.inst_parser = InstructionParser()
        self.code_parser = CodeParser()
        self.classifier = FileClassifier(self.plugin["classification_rules"])
        self.grapher = DependencyGrapher()
        self.kg_builder = KnowledgeGrapher()
        self.scope_mapper = ScopeMapper()
        self.chunker = ContextChunker()
    
    def build(self, pdf_path: str, instructions_path: str, code_dir: str) -> Dict:
        # Stage 1: Parse inputs
        user_stories = self.us_parser.parse(pdf_path)
        directives = self.inst_parser.parse(instructions_path)
        source_files = [self.code_parser.parse_file(f) 
                       for f in self._discover_files(code_dir)]
        
        # Stage 2: Build indexes
        classifications = [self.classifier.classify(f["file"], f) 
                          for f in source_files]
        dep_graph = self.grapher.build(source_files)
        knowledge_graph = self.kg_builder.build(source_files, code_dir)
        
        # Stage 3: Map US → files
        us_file_map = self.scope_mapper.map(
            user_stories["user_stories"], classifications, self.framework
        )
        
        # Stage 4: Assemble master index
        indexed = {
            "user_stories": user_stories,
            "directives": directives,
            "files": {f["file"]: f for f in source_files},
            "classifications": classifications,
            "dependency_graph": dep_graph,
            "knowledge_graph": knowledge_graph,
            "us_to_file_map": us_file_map
        }
        
        return indexed
    
    def get_context_pack(self, indexed: Dict, metric: str, target: str) -> Dict:
        return self.chunker.build_pack(metric, target, indexed)
```

---

## Usage Example

```python
# Build context once
builder = ContextBuilder(framework="angular")
indexed = builder.build(
    pdf_path="user_stories.pdf",
    instructions_path="angularinstructions.md",
    code_dir="output/src/"
)

# Get context packs for each metric
for us in indexed["user_stories"]["user_stories"]:
    intent_pack = builder.get_context_pack(
        indexed, "intent_alignment", us["id"]
    )
    # Pass to Metric Executor...

for file_path in indexed["files"]:
    hallucination_pack = builder.get_context_pack(
        indexed, "hallucination", file_path
    )
    # Pass to Metric Executor...
```

---

## Output Schema (Master Index)

```json
{
  "user_stories": { ... },
  "directives": { ... },
  "files": { "<path>": <parsed_file_data> },
  "classifications": [ ... ],
  "dependency_graph": { ... },
  "knowledge_graph": { ... },
  "us_to_file_map": { ... }
}
```

---

## Tech Dependencies

```
pdfplumber          PDF parsing
markdown-it-py      Markdown parsing
tree-sitter         Multi-language AST
tree-sitter-languages  Pre-built grammars
networkx            Dependency graphs
pyyaml              Plugin config loading
anthropic           LLM-assisted parsing
```

---

## Build Order

```
Day 1-2:  pdf_parser + instruction_parser
Day 3-4:  code_parser (Tree-sitter setup for TS first)
Day 5:    file_classifier
Day 6-7:  dependency_grapher + knowledge_grapher
Day 8-9:  scope_mapper (rule + LLM hybrid)
Day 10:   context_chunker
Day 11:   builder integration + end-to-end test
Day 12:   plugin YAML schema + Angular plugin
```

---

Want me to build the actual code for any specific module — starting with `pdf_parser.py` or `code_parser.py` (Tree-sitter setup)?
