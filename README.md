<a id="top"></a>

<div align="center">
  <h1>Java to Python Test Suite</h1>
  <p><em>Verification-first test infrastructure for secure, dependency-aware Java to Python translation services.</em></p>
</div>

![License](https://img.shields.io/github/license/hkevin01/java-to-python-test-suite?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/hkevin01/java-to-python-test-suite?style=flat-square)
![Issues](https://img.shields.io/github/issues/hkevin01/java-to-python-test-suite?style=flat-square)
![Python](https://img.shields.io/badge/python-3.11%2B-blue?style=flat-square&logo=python)
![Pytest](https://img.shields.io/badge/pytest-8.x-0A9EDC?style=flat-square&logo=pytest)
![Security Tests](https://img.shields.io/badge/security-tests%20included-success?style=flat-square)

## Executive Summary

This project uses a Python + pytest stack because it maximizes test expressiveness, async API coverage, and security-focused validation in one cohesive framework. The suite is intentionally built around comparison and traceability: each major requirement is represented in marker groups, assertion patterns, dependency ordering tests, and visual models.

### Why This Stack, How It Is Used, and Benefits

| <sub>Technology</sub> | <sub>Why Used</sub> | <sub>How Used in This Suite</sub> | <sub>Benefit Over Alternatives</sub> |
|---|---|---|---|
| <sub>Python 3.11+</sub> | <sub>Fast iteration and excellent testing ecosystem</sub> | <sub>Executes all test layers and fixture logic</sub> | <sub>Lower friction than Java/JUnit for mixed async + security test authoring</sub> |
| <sub>pytest</sub> | <sub>Marker-based structure and fixture system</sub> | <sub>Separates unit/integration/correctness/negative/adversarial pipelines</sub> | <sub>Better parametrization and fixture ergonomics than unittest</sub> |
| <sub>pytest-asyncio</sub> | <sub>Native async compatibility</sub> | <sub>Runs async endpoint tests without custom event-loop wrappers</sub> | <sub>Cleaner than ad-hoc loop management</sub> |
| <sub>httpx + ASGITransport</sub> | <sub>In-process API contract testing</sub> | <sub>Calls API endpoints with dependency overrides and mock backends</sub> | <sub>Faster and more deterministic than external server + requests</sub> |
| <sub>cryptography + PyJWT</sub> | <sub>Realistic auth-path verification</sub> | <sub>Generates RSA keys and signs test JWTs at runtime</sub> | <sub>Stronger coverage than static token-only tests</sub> |
| <sub>javalang</sub> | <sub>Java structure awareness in validation workflows</sub> | <sub>Supports parser-oriented assertions in unit tests</sub> | <sub>More reliable than regex-only Java parsing checks</sub> |

> [!IMPORTANT]
> The suite verifies not only correctness, but also translation safety and dependency order requirements, including base-class-before-subclass guarantees through topological sorting tests.

## Table of Contents

- [Executive Summary](#executive-summary)
- [Overview](#overview)
- [Requirements to Validation Mapping](#requirements-to-validation-mapping)
- [Requirements Verification and Validation](#requirements-verification-and-validation)
- [Architecture](#architecture)
- [Object Model](#object-model)
- [Dependency Graph and Topological Sort](#dependency-graph-and-topological-sort)
- [Why Kahn's Algorithm Matters Here](#why-kahns-algorithm-matters-here)
- [Visualization as a Verification Tool](#visualization-as-a-verification-tool)
- [Technology Stack Decision Matrix](#technology-stack-decision-matrix)
- [Test Suite Breakdown](#test-suite-breakdown)
- [Scientific and Computer Science Algorithm Catalog](#scientific-and-computer-science-algorithm-catalog)
- [Tool Compliance for Top Secret SCI/SCIF Regulated Environments](#tool-compliance-for-top-secret-sciscif-regulated-environments)
- [Setup and Installation](#setup-and-installation)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Overview

This repository is a dedicated test harness for a Java-to-Python translation service. It validates parser behavior, method/type fidelity, API contract integrity, authorization controls, guardrail enforcement, and adversarial resilience. It is designed for teams that need reproducible quality and security checks before releasing translation features.

> [!IMPORTANT]
> The suite assumes an external orchestrator source path and environment variables are available as configured in `conftest.py`.

Core value for this project:

- Confirms required behavior with explicit assertions (not heuristic checks only).
- Compares expected ordering and output properties against actual responses.
- Detects failures in dependency ordering and cycle handling early.
- Verifies that translation order favors reusable base components before dependents.

<p align="right">(<a href="#top">back to top</a>)</p>

## Requirements to Validation Mapping

| <sub>Requirement</sub> | <sub>Implementation Focus</sub> | <sub>Evidence in Test Suite</sub> | <sub>Outcome Verified</sub> |
|---|---|---|---|
| <sub>Parse Java artifacts safely</sub> | <sub>Parser and class-info extraction paths</sub> | <sub>`tests/unit/test_java_parsing.py`</sub> | <sub>AST/data extraction is stable for normal and malformed inputs</sub> |
| <sub>Build dependency graph correctly</sub> | <sub>Intra-project edge construction</sub> | <sub>`tests/unit/test_dependency_graph.py`</sub> | <sub>No self-loops, no JDK noise, valid class map</sub> |
| <sub>Sort translation order by dependency</sub> | <sub>Topological ordering logic</sub> | <sub>`tests/unit/test_topological_sort.py`</sub> | <sub>Dependencies appear before dependent classes</sub> |
| <sub>Translate base classes before subclasses</sub> | <sub>Ordering invariant in project translation plan</sub> | <sub>`tests/unit/test_topological_sort.py` and `tests/integration/test_project_translate_api.py`</sub> | <sub>Base abstractions precede concrete subclasses/services</sub> |
| <sub>Detect cycles without dropping files</sub> | <sub>Cycle fallback behavior</sub> | <sub>`tests/adversarial/test_circular_dependencies.py` and unit cycle tests</sub> | <sub>`had_cycle` is true and all files remain represented</sub> |
| <sub>Block unsafe or manipulative input</sub> | <sub>Input guardrails</sub> | <sub>`tests/adversarial/test_prompt_injection.py` and `tests/unit/test_guardrails.py`</sub> | <sub>Injection/secret patterns rejected before model path</sub> |
| <sub>Enforce RBAC and policy boundaries</sub> | <sub>JWT + permission checks</sub> | <sub>`tests/negative/test_rbac_enforcement.py`</sub> | <sub>Unauthorized roles/actions are denied</sub> |

<p align="right">(<a href="#top">back to top</a>)</p>

## Requirements Verification and Validation

This suite applies both verification and validation:

- Verification asks: are we building the system right against explicit requirements?
- Validation asks: are we building the right behavior for secure translation operations?

### V&V Strategy Matrix

| <sub>Requirement Area</sub> | <sub>Verification Method</sub> | <sub>Validation Method</sub> | <sub>Pass Criteria</sub> | <sub>Primary Evidence</sub> |
|---|---|---|---|---|
| <sub>Dependency graph correctness</sub> | <sub>Unit assertions on graph edges and node invariants</sub> | <sub>Integration checks of API dependency output</sub> | <sub>No self-loops, no missing files, dependency-first order</sub> | <sub>`tests/unit/test_dependency_graph.py`, `tests/integration/test_project_translate_api.py`</sub> |
| <sub>Topological ordering (base before subclass)</sub> | <sub>Unit invariant checks for order index relationships</sub> | <sub>Project-level translate API response order checks</sub> | <sub>For every edge A depends on B, index(B) < index(A)</sub> | <sub>`tests/unit/test_topological_sort.py`, `tests/integration/test_project_translate_api.py`</sub> |
| <sub>Cycle detection robustness</sub> | <sub>Unit and adversarial cycle test scenarios</sub> | <sub>End-to-end circular project request handling</sub> | <sub>`had_cycle` true on cyclic input, all files retained in output</sub> | <sub>`tests/adversarial/test_circular_dependencies.py`, `tests/unit/test_topological_sort.py`</sub> |
| <sub>Security guardrails</sub> | <sub>Unit and adversarial pattern blocking tests</sub> | <sub>API-level blocked request behavior checks</sub> | <sub>Injection and credential patterns rejected before unsafe processing</sub> | <sub>`tests/unit/test_guardrails.py`, `tests/adversarial/test_prompt_injection.py`</sub> |
| <sub>RBAC and auth correctness</sub> | <sub>Negative role/permission tests</sub> | <sub>Unauthorized API paths return denied responses</sub> | <sub>Role permissions enforced with no privilege escalation</sub> | <sub>`tests/negative/test_rbac_enforcement.py`, integration auth tests</sub> |
| <sub>Output structure fidelity</sub> | <sub>Correctness tests over syntax/import/signatures</sub> | <sub>Workflow-level usage consistency checks</sub> | <sub>Outputs remain parseable and structurally aligned to expectations</sub> | <sub>`tests/correctness/*.py`</sub> |

### Verification Pipeline

```mermaid
flowchart TD
  A[Requirements] --> B[Unit Verification]
  B --> C[Integration Verification]
  C --> D[Negative and Adversarial Verification]
  D --> E[Validation Against Runtime Behaviors]
  E --> F[Release Confidence Decision]
```

### Validation Acceptance Gates

| <sub>Gate</sub> | <sub>Scope</sub> | <sub>Command Pattern</sub> | <sub>Minimum Acceptance</sub> |
|---|---|---|---|
| <sub>Gate 1</sub> | <sub>Core logic verification</sub> | <sub>`pytest -m unit -q`</sub> | <sub>All dependency/order/parser tests pass</sub> |
| <sub>Gate 2</sub> | <sub>API contract verification</sub> | <sub>`pytest -m integration -q`</sub> | <sub>Endpoint contract fields and ordering checks pass</sub> |
| <sub>Gate 3</sub> | <sub>Security validation</sub> | <sub>`pytest -m negative -q && pytest -m adversarial -q`</sub> | <sub>RBAC, injection, and egress/model policy checks pass</sub> |
| <sub>Gate 4</sub> | <sub>Output quality validation</sub> | <sub>`pytest -m correctness -q`</sub> | <sub>Output syntax/structure/import quality checks pass</sub> |
| <sub>Gate 5</sub> | <sub>Full-system confidence</sub> | <sub>`pytest -q`</sub> | <sub>No regressions across all marker groups</sub> |

### Traceability Notes

- Requirement-to-test traceability is explicit through marker groups and targeted modules.
- Visualization-to-requirement traceability is captured by architecture, object model, and dependency diagrams.
- Algorithm-to-requirement traceability is captured by Kahn ordering assertions that enforce base-before-subclass translation.

> [!NOTE]
> V&V is strongest when failures are triaged by marker group first, then by requirement area, so remediation stays requirement-focused rather than only test-focused.

<p align="right">(<a href="#top">back to top</a>)</p>

## Architecture

```mermaid
flowchart LR
  A[Fixture Corpus: Java Inputs] --> B[Pytest Marker Groups]
  B --> C[Unit Validations]
  B --> D[Integration Endpoint Contracts]
  B --> E[Negative Security and RBAC]
  B --> F[Adversarial Guardrail Tests]
  C --> G[Dependency Graph + Topological Sort Validation]
  D --> H[Translate and Translate-Project API Behavior]
  E --> H
  F --> H
  G --> I[Confidence in Ordering and Requirements]
  H --> I
```

Architecture intent:

- Marker groups isolate concerns so each risk area is testable independently.
- Unit tests validate deterministic algorithmic behavior (graph and order).
- Integration tests confirm API contract fields like `dependency_order` and `had_cycle`.
- Security suites ensure unsafe requests fail fast and auditable paths stay intact.

<p align="right">(<a href="#top">back to top</a>)</p>

## Object Model

```mermaid
classDiagram
  class FileEntry {
    +string filename
    +string source
    +class_info
    +set dependencies
    +int order
  }

  class ProjectTranslationPlan {
    +list ordered_files
    +map class_map
    +bool had_cycle
  }

  class JavaClassInfo {
    +string name
    +bool is_interface
    +bool is_abstract
    +set imports
    +set methods
  }

  ProjectTranslationPlan "1" --> "many" FileEntry : contains
  FileEntry --> JavaClassInfo : parsed_from
```

How this model helps:

- Makes ordering state explicit (`order`, `dependencies`, `had_cycle`).
- Supports comparison between parsed structure and output expectations.
- Enables requirement-level assertions that are easy to reason about in tests.

<p align="right">(<a href="#top">back to top</a>)</p>

## Dependency Graph and Topological Sort

The translation planner builds a directed dependency graph where each node is a class/file and edges represent prerequisite relationships (for example, subclass depends on base class).

```mermaid
flowchart TD
  A[AbstractProcessor] --> B[PaymentProcessor]
  C[Order] --> D[OrderService]
  E[IRepository] --> F[OrderRepository]
  C --> F
```

The expected translation order is dependency-first:

1. Base abstractions and interfaces.
2. Core domain models.
3. Concrete implementations and services.

This is why tests verify examples such as Order before OrderService and AbstractProcessor before PaymentProcessor.

<details>
<summary>Dependency ordering checkpoints used by the suite</summary>

| <sub>Ordering Check</sub> | <sub>Why It Matters</sub> | <sub>Test Evidence</sub> |
|---|---|---|
| <sub>`Order` before `OrderService`</sub> | <sub>Service methods require model definitions first</sub> | <sub>Unit and integration ordering assertions</sub> |
| <sub>`AbstractProcessor` before `PaymentProcessor`</sub> | <sub>Subclass translation needs base contract context</sub> | <sub>Unit topological ordering assertions</sub> |
| <sub>`IRepository` before `OrderRepository`</sub> | <sub>Interface constraints should be available before implementation</sub> | <sub>Unit topological ordering assertions</sub> |
| <sub>Cycle path still returns all files</sub> | <sub>Production robustness under imperfect source graphs</sub> | <sub>Circular dependency adversarial/unit tests</sub> |

</details>

<p align="right">(<a href="#top">back to top</a>)</p>

## Why Kahn's Algorithm Matters Here

### What is Kahn's Algorithm? (Layman's Explanation)

Imagine you have a to-do list with dependencies:
- Task A: "Learn Python" (must do first)
- Task B: "Build a web app" (depends on Task A - you need Python knowledge)
- Task C: "Deploy the app" (depends on Task B - you need a working app to deploy)

You can't do Task B until Task A is done. You can't do Task C until Task B is done. **Kahn's algorithm automatically figures out the correct order to do tasks when there are many interdependencies.**

In our case, we have Java classes instead of tasks:
- Order.java (no dependencies - do first)
- OrderService.java (depends on Order)
- OrderRepository.java (depends on both Order and OrderService)

Kahn's algorithm ensures Order.java is translated to Python before OrderService.java, which is translated before OrderRepository.java.

### How Kahn's Algorithm Works (Step by Step)

**Step 1: Count Prerequisites (In-Degree)**
For each class, count how many other classes it needs:
```
Order:             0 dependencies (no prerequisites)
OrderService:      1 dependency (depends on Order)
OrderRepository:   2 dependencies (depends on Order and OrderService)
```

**Step 2: Find Classes with Zero Prerequisites**
Start with classes that don't depend on anything:
```
Queue = [Order]  (has 0 dependencies)
```

**Step 3: Process One Class at a Time**
- Take Order from the queue
- Tell all classes that depend on Order: "Order is done!"
- OrderService loses one dependency (Order is now satisfied)
- OrderRepository loses one dependency (Order is now satisfied)
- Check if any class now has zero dependencies:
  - OrderService: 1 - 1 = 0 dependencies left → Add to queue!
```
Processed = [Order]
Queue = [OrderService]
```

**Step 4: Repeat**
- Take OrderService from the queue
- Tell OrderRepository: "OrderService is done!"
- OrderRepository: 2 - 1 = 1 dependency left (still needs Order, but it's already done)
  - Actually, Order was already processed, so OrderRepository should have 1 left
  - But both its dependencies (Order, OrderService) are done → Add to queue!
```
Processed = [Order, OrderService]
Queue = [OrderRepository]
```

- Take OrderRepository from the queue
- No classes depend on it
```
Processed = [Order, OrderService, OrderRepository]
Queue = []  (empty - we're done!)
```

**Step 5: Detect Cycles**
If some classes remain with unmet dependencies after processing everything, there's a **circular dependency** (cycle):
- A depends on B
- B depends on C
- C depends on A (creates a circle!)

These classes can't be properly ordered, but the algorithm includes them anyway so you're aware of the problem.

### Algorithm Pseudo-Code

```
function KahnSort(graph):
    // Count how many dependencies each node has
    for each node in graph:
        in_degree[node] = count of nodes it depends on
    
    // Find who depends on whom (reverse lookup)
    for each edge (A depends on B):
        dependents[B].add(A)
    
    // Start with nodes that have no dependencies
    queue = [all nodes where in_degree = 0]
    result = []
    
    // Process nodes in order
    while queue is not empty:
        current = queue.pop()
        result.add(current)
        
        // For each node that depends on current:
        for each dependent in dependents[current]:
            dependent.in_degree -= 1
            if dependent.in_degree = 0:
                queue.add(dependent)
    
    // Check for cycles
    if result.size < graph.size:
        had_cycle = TRUE
        // Add remaining nodes (they're in a cycle)
        result.add(remaining nodes)
    
    return (result, had_cycle)
```

### Real-World Code Example from This Project

When we have Java files:

```java
// Order.java
public class Order { ... }

// OrderService.java
public class OrderService {
    private Order order;  // depends on Order!
    ...
}

// OrderRepository.java
public interface OrderRepository {
    Order findById(String id);  // depends on Order!
}
```

Kahn's algorithm outputs: `[Order, OrderService, OrderRepository]`

This guarantees:
- Order is translated first
- OrderService can reference Order class (exists in Python)
- OrderRepository can reference Order class (exists in Python)

### Why Not Just Random Order?

If we translated OrderService before Order:
```python
class OrderService:
    def __init__(self):
        self.order: Order  # ERROR! Order not defined yet!
```

This fails because Order doesn't exist yet. Kahn's algorithm prevents this.

### High-level behavior (The original formulation):

1. Compute in-degree for each node.
2. Start with nodes that have in-degree 0 (no unmet dependencies).
3. Remove processed nodes and decrement neighbors' in-degree.
4. Continue until all nodes are processed.
5. If nodes remain with non-zero in-degree, a cycle exists.

In this test suite, that behavior directly supports translation correctness:

- Guarantees dependency-first ordering for base classes and shared contracts.
- Prevents subclass-first generation that can create invalid imports/signatures.
- Detects cycles early while still preserving a complete output list for diagnostics.

```mermaid
sequenceDiagram
  participant Graph as Dependency Graph
  participant Kahn as Kahn Sort (In-Degree)
  participant Planner as Translation Planner
  Graph->>Kahn: Nodes + dependency edges
  Kahn->>Kahn: 1. Compute in-degree (# dependencies per node)
  Kahn->>Kahn: 2. Find nodes with in-degree = 0
  Kahn->>Kahn: 3. Process each in order, decrement neighbors
  Kahn->>Kahn: 4. Continue until queue empty
  Kahn->>Kahn: 5. Check if nodes remain (cycle detection)
  Kahn-->>Planner: dependency_order list
  Kahn-->>Planner: had_cycle flag
  Planner-->>Planner: translate base classes before subclasses
```

> [!TIP]
> Kahn's approach is deterministic and testable: each assertion can verify that every dependency index is lower than its dependent index. The algorithm guarantees: if class B must be translated before class A (A depends on B), then index(B) < index(A) in the output list.

<p align="right">(<a href="#top">back to top</a>)</p>

## Visualization as a Verification Tool

Visualizations in this README are not decorative. They reduce ambiguity when comparing implemented function behavior against requirements.

| <sub>Visualization</sub> | <sub>Confirms</sub> | <sub>Comparison Benefit</sub> |
|---|---|---|
| <sub>Architecture flowchart</sub> | <sub>End-to-end validation pipeline</sub> | <sub>Quickly spots missing validation layers</sub> |
| <sub>Object model diagram</sub> | <sub>Data structures and relationships</sub> | <sub>Confirms required fields exist for assertions</sub> |
| <sub>Dependency graph diagram</sub> | <sub>Expected dependency direction</sub> | <sub>Makes ordering mistakes obvious during review</sub> |
| <sub>Kahn sequence diagram</sub> | <sub>Algorithm steps and outputs</sub> | <sub>Aligns function behavior with requirement statements</sub> |

How this helps requirement comparison:

- Requirement text says dependency-first translation.
- Graph + sequence diagrams show exactly how dependency-first behavior is enforced.
- Unit tests then compare actual order indices to required invariants.
- Integration tests compare API `dependency_order` to expected file precedence.

<p align="right">(<a href="#top">back to top</a>)</p>

## Technology Stack Decision Matrix

| <sub>Stack Part</sub> | <sub>Chosen Option</sub> | <sub>Alternative</sub> | <sub>Why Chosen for This Project</sub> | <sub>Practical Benefit</sub> |
|---|---|---|---|---|
| <sub>Test framework</sub> | <sub>pytest</sub> | <sub>unittest</sub> | <sub>Marker groups and fixture composition scale better for layered suites</sub> | <sub>Faster targeted runs and cleaner test organization</sub> |
| <sub>Async testing</sub> | <sub>pytest-asyncio</sub> | <sub>custom loop management</sub> | <sub>Native async test support without boilerplate</sub> | <sub>Lower maintenance and fewer flaky async tests</sub> |
| <sub>API client</sub> | <sub>httpx + ASGITransport</sub> | <sub>requests + live server</sub> | <sub>In-process execution keeps integration tests deterministic</sub> | <sub>Better speed and less CI networking variability</sub> |
| <sub>Auth validation</sub> | <sub>cryptography + PyJWT</sub> | <sub>static token strings</sub> | <sub>Runtime key/signature generation tests real verification paths</sub> | <sub>Higher confidence in RBAC behavior</sub> |
| <sub>Java structure parsing</sub> | <sub>javalang</sub> | <sub>regex parsing</sub> | <sub>Structural parsing avoids brittle text matching</sub> | <sub>More robust dependency and class extraction checks</sub> |

<details>
<summary>Technology usage map by test concern</summary>

| <sub>Test Concern</sub> | <sub>Main Technology</sub> | <sub>Role</sub> |
|---|---|---|
| <sub>Parser and graph correctness</sub> | <sub>pytest + javalang</sub> | <sub>Validates class extraction and dependency edges</sub> |
| <sub>Endpoint behavior</sub> | <sub>pytest-asyncio + httpx</sub> | <sub>Exercises translate endpoints and payload contracts</sub> |
| <sub>RBAC and token handling</sub> | <sub>cryptography + PyJWT</sub> | <sub>Generates realistic signed JWTs for role checks</sub> |
| <sub>Guardrails and adversarial handling</sub> | <sub>pytest markers + fixtures</sub> | <sub>Enforces injection/secret blocking expectations</sub> |

</details>

<p align="right">(<a href="#top">back to top</a>)</p>

## Testing & Quality Assurance Tool Integration Matrix

This test suite can be enhanced through integration with specialized testing, analysis, and verification tools. Below are recommended integrations organized by capability:

### Static Code Analysis Tools (Top-to-Bottom Requirements Verification)

| <sub>Tool</sub> | <sub>Purpose</sub> | <sub>Integration Point</sub> | <sub>Validates</sub> | <sub>Python Support</sub> | <sub>Cost Model</sub> |
|---|---|---|---|---|---|
| <sub>**Klocwork** (Perforce)</sub> | <sub>SAST - Security, quality, reliability</sub> | <sub>Pre-commit hooks, CI/CD pipeline</sub> | <sub>Security vulnerabilities, code defects, reliability issues</sub> | <sub>✅ Yes</sub> | <sub>Enterprise/Commercial</sub> |
| <sub>**SonarQube**</sub> | <sub>Code quality & maintainability</sub> | <sub>Post-test analysis, quality gates</sub> | <sub>Code quality, technical debt, duplication, test coverage</sub> | <sub>✅ Yes</sub> | <sub>Open-source/Commercial</sub> |
| <sub>**Checkmarx (SAST)**</sub> | <sub>Enterprise security scanning</sub> | <sub>Pipeline integration, compliance</sub> | <sub>Deep vulnerability analysis, compliance standards, OWASP</sub> | <sub>✅ Yes</sub> | <sub>Enterprise/Commercial</sub> |
| <sub>**Coverity** (Synopsys)</sub> | <sub>Deep static analysis</sub> | <sub>Build integration, incremental analysis</sub> | <sub>Memory/security issues, race conditions</sub> | <sub>✅ Yes</sub> | <sub>Enterprise/Commercial</sub> |
| <sub>**Bandit**</sub> | <sub>Python security scanning</sub> | <sub>Pre-commit, CI integration</sub> | <sub>Python security issues, hardcoding secrets</sub> | <sub>✅ Yes (Python-specific)</sub> | <sub>Open-source</sub> |
| <sub>**ESLint/Pylint**</sub> | <sub>Linting & style</sub> | <sub>Git hooks, pre-flight checks</sub> | <sub>Code style, suspicious patterns, imports</sub> | <sub>✅ Yes (Pylint)</sub> | <sub>Open-source</sub> |

**Why multiple tools?** Each excels in different domains:
- Klocwork for security-first orgs needing compliance-grade SAST
- SonarQube for quality gates and technical debt tracking
- Checkmarx when regulatory/enterprise security is primary
- Bandit/Pylint for lightweight pre-commit gating

### Test Execution & Measurement Tools

| <sub>Tool</sub> | <sub>Purpose</sub> | <sub>Integration Point</sub> | <sub>Metrics Collected</sub> | <sub>Use Case</sub> | <sub>Cost</sub> |
|---|---|---|---|---|---|
| <sub>**pytest** (current)</sub> | <sub>Unit/integration test framework</sub> | <sub>Direct test runner</sub> | <sub>Pass/fail, execution time</sub> | <sub>Core test execution</sub> | <sub>Open-source</sub> |
| <sub>**pytest-cov**</sub> | <sub>Code coverage measurement</sub> | <sub>Coverage plugin, post-test</sub> | <sub>Line/branch coverage %</sub> | <sub>Verify guardrails touch all code paths</sub> | <sub>Open-source</sub> |
| <sub>**Codecov**</sub> | <sub>Coverage tracking & trending</sub> | <sub>CI upload, GitHub integration</sub> | <sub>Coverage trends, PR diffs</sub> | <sub>Long-term quality visibility</sub> | <sub>Free/Pro</sub> |
| <sub>**Datadog**</sub> | <sub>Continuous testing & monitoring</sub> | <sub>API instrumentation</sub> | <sub>Test performance, flakiness</sub> | <sub>Detect regression patterns</sub> | <sub>Commercial</sub> |
| <sub>**LoadRunner**</sub> | <sub>Performance and load testing</sub> | <sub>Scheduled pipeline stage, release gate</sub> | <sub>Response times, throughput, error rate, SLA compliance</sub> | <sub>Validate API under expected translation volume</sub> | <sub>Commercial</sub> |

**Recommended first addition:** `pytest-cov` to verify that guardrail code paths (input_guard, output_guard, provider_lock) are fully exercised.

### Mutation Testing (Test Quality Verification)

| <sub>Tool</sub> | <sub>Purpose</sub> | <sub>How It Works</sub> | <sub>Value for This Suite</sub> | <sub>Python Support</sub> |
|---|---|---|---|---|
| <sub>**Stryker**</sub> | <sub>Mutation testing framework</sub> | <sub>Modifies code, reruns tests</sub> | <sub>Verifies tests catch real bugs</sub> | <sub>✅ Yes</sub> |
| <sub>**PIT**</sub> | <sub>Bytecode mutation (Java/JVM)</sub> | <sub>Mutates compiled bytecode</sub> | <sub>Validates our test harness quality</sub> | <sub>✅ (via JVM)</sub> |

**Application to this suite:** Run mutation tests on guardrails code (input_guard, output_guard, provider_lock) to ensure rejection logic is properly tested.

### Dependency & Supply Chain Security

| <sub>Tool</sub> | <sub>Purpose</sub> | <sub>Scans</sub> | <sub>Integration</sub> | <sub>Python Support</sub> |
|---|---|---|---|---|
| <sub>**Snyk**</sub> | <sub>Dependency vulnerability scanning</sub> | <sub>requirements.txt, package manifests</sub> | <sub>Pre-commit, PR checks, CI</sub> | <sub>✅ Yes</sub> |
| <sub>**OWASP Dependency-Check**</sub> | <sub>Known vulnerability database</sub> | <sub>Dependencies, transitive</sub> | <sub>CLI, Maven/Gradle, CI</sub> | <sub>✅ Yes</sub> |
| <sub>**Black Duck** (Synopsys)</sub> | <sub>License/composition analysis</sub> | <sub>Codebases, dependencies</sub> | <sub>CI pipeline, compliance</sub> | <sub>✅ Yes</sub> |
| <sub>**pip-audit**</sub> | <sub>Python package auditing</sub> | <sub>pip requirements</sub> | <sub>GitHub Actions, pre-commit</sub> | <sub>✅ Yes (Python-specific)</sub> |

**Why this matters:** fastapi, pytest, javalang, and cryptography dependencies must remain secure. Snyk + pip-audit provide light/fast scanning; Black Duck for enterprise compliance.

### Requirements Verification & Traceability Tools

| <sub>Tool</sub> | <sub>Function</sub> | <sub>Integration</sub> | <sub>Traceability</sub> | <sub>Compliance</sub> |
|---|---|---|---|---|
| <sub>**Azure DevOps Test Plans**</sub> | <sub>Requirements↔Tests mapping</sub> | <sub>Work items, test suites</sub> | <sub>Bi-directional links</sub> | <sub>CMMI/ISO ready</sub> |
| <sub>**Jira Xray**</sub> | <sub>Test management within Jira</sub> | <sub>Issues, test runs, coverage</sub> | <sub>Requirement→Test→Result</sub> | <sub>Regulatory (FDA, etc.)</sub> |
| <sub>**TestRail**</sub> | <sub>Standalone test management</sub> | <sub>API, CI integration</sub> | <sub>Test case traceability</sub> | <sub>SOC 2, HIPAA compatible</sub> |
| <sub>**ReqIF Editor**</sub> | <sub>Requirements interchange format</sub> | <sub>File-based traceability</sub> | <sub>Spec→Design→Test</sub> | <sub>Automotive (ASIL) standard</sub> |

**Current project:** README.md serves as living requirements. For regulated environments, migrate to one of above tools to create formal traceability matrix.

### DevOps & CI/CD Integration Points

| <sub>Pipeline Stage</sub> | <sub>Tool Category</sub> | <sub>Recommended Tool</sub> | <sub>What It Checks</sub> |
|---|---|---|---|
| <sub>**Pre-commit**</sub> | <sub>Linting + Security</sub> | <sub>Bandit, Pylint, Pre-commit hooks</sub> | <sub>Fast rejection of obvious issues</sub> |
| <sub>**Build**</sub> | <sub>Static Analysis</sub> | <sub>Klocwork, SonarQube scanner</sub> | <sub>Deep security & quality analysis</sub> |
| <sub>**Test**</sub> | <sub>Execution + Coverage</sub> | <sub>pytest + pytest-cov</sub> | <sub>Functional correctness, coverage %</sub> |
| <sub>**Mutation**</sub> | <sub>Test Quality</sub> | <sub>Stryker or PIT</sub> | <sub>Are tests strong enough?</sub> |
| <sub>**Dependency Scan**</sub> | <sub>Supply Chain</sub> | <sub>Snyk + pip-audit</sub> | <sub>Known vulnerabilities in deps</sub> |
| <sub>**Compliance**</sub> | <sub>Reporting</sub> | <sub>SonarQube/Checkmarx dashboards</sub> | <sub>Meet quality gates, audit trail</sub> |

### Top-to-Bottom Requirements Verification Example Flow

```mermaid
graph TD
    A[Requirements<br/>README.md] -->|Defined as test markers| B[Test Suite<br/>387 tests]
    B -->|Run on every commit| C[pytest<br/>Unit/Int/Correctness]
    C -->|Coverage tracked| D[pytest-cov<br/>Code coverage %]
    D -->|Trending| E[Codecov<br/>Historical view]
    C -->|Mutation test| F[Stryker<br/>Test quality]
    F -->|Validates| G{Tests strong<br/>enough?}
    G -->|Yes| H[SonarQube<br/>Quality gates]
    C -->|Security scan| I[Klocwork/Checkmarx<br/>Vulnerability detection]
    I -->|Verify| J[Zero high-risk<br/>findings]
    K[requirements.txt] -->|Supply chain scan| L[Snyk/pip-audit<br/>Dependency check]
    H -->|Release gate| M[Deploy<br/>with confidence]
    J -->|Security approval| M
    L -->|No vulns found| M
    style A fill:#e1f5ff
    style M fill:#c8e6c9
```

This flow ensures:
1. Requirements are explicit (README)
2. Tests verify requirements (pytest suite)
3. Tests are strong (mutation testing)
4. Code is secure (static analysis + SAST)
5. Dependencies are safe (supply chain scanning)
6. Quality gates passed (SonarQube)

<p align="right">(<a href="#top">back to top</a>)</p>

## Integration Implementation Patterns

### 1. Code Coverage with pytest-cov

Add coverage measurement to verify all guardrail code is exercised:

```bash
# Run tests with coverage
pytest --cov=guardrails --cov=core --cov-report=html --cov-report=term

# Verify minimum coverage threshold
pytest --cov=guardrails --cov-fail-under=90
```

In CI/CD (GitHub Actions example):
```yaml
- name: Run tests with coverage
  run: pytest --cov=guardrails --cov=core --cov-report=xml

- name: Upload coverage to Codecov
  uses: codecov/codecov-action@v3
  with:
    files: ./coverage.xml
```

**Why this matters:** Guardrails (input_guard.py, output_guard.py) must have zero uncovered branches to ensure all security checks are tested.

### 2. Security Scanning with Bandit (Lightweight Pre-commit)

Add Python security scanning before commit:

```bash
# Install Bandit
pip install bandit

# Scan project
bandit -r guardrails/ core/ api/ tools/ -f json -o bandit-report.json

# Fail on medium+ severity
bandit -r . -ll  # -ll = medium level and above
```

Pre-commit hook (`.pre-commit-config.yaml`):
```yaml
- repo: https://github.com/PyCQA/bandit
  rev: 1.7.5
  hooks:
    - id: bandit
      args: ['-ll']  # Medium severity minimum
      exclude: tests/
```

**Focus areas:** Detect hardcoded secrets, SQL injection patterns, insecure random usage in guardrails and auth modules.

### 3. Dependency Vulnerability Scanning

Quick setup with pip-audit (Python-specific):

```bash
# Install pip-audit
pip install pip-audit

# Check dependencies
pip-audit --desc  # Show vulnerability descriptions

# In CI, fail on high-severity
pip-audit --fail-on high
```

GitHub Actions integration:
```yaml
- name: Check dependencies for vulnerabilities
  run: pip-audit --fail-on high
```

**Critical dependencies to monitor:**
- fastapi (API framework)
- cryptography (JWT/RBAC)
- javalang (Java parsing)
- pydantic (data validation)

### 4. Static Code Quality with SonarQube (Optional, Enterprise)

For organizations with SonarQube instance:

```bash
# Install SonarScanner
pip install sonarscan

# Run analysis (requires sonar.projectKey, sonar.host.url, sonar.login)
sonar-scanner \
  -Dsonar.projectKey=java-to-python \
  -Dsonar.host.url=https://sonarqube.company.com \
  -Dsonar.login=$SONAR_TOKEN
```

Quality gate conditions:
- Coverage > 80%
- Duplicated lines < 5%
- Code smells < 10
- No critical issues

### 5. Mutation Testing with Stryker (Test Validation)

Verify that tests catch real bugs by mutating code:

```bash
# Install Stryker for Python
pip install mutmut

# Run mutation tests on guardrails
mutmut run --paths-to-mutate=guardrails

# Generate HTML report
mutmut html
```

Example: Test that `input_guard.py` rejection logic is properly tested:
```bash
mutmut run --paths-to-mutate=guardrails/input_guard.py \
  --tests-dir=tests/adversarial
```

**Success criteria:** > 80% mutation score (tests kill > 80% of mutants)

### 6. Compliance Reporting & Traceability (Regulated Environments)

For organizations requiring formal verification:

**Current state** (README-based):
```
README.md
├── Requirements section
├── Test suite breakdown
├── Unit/Integration/Correctness/Negative/Adversarial breakdown
└── Maps to test files
```

**Migrate to** (TestRail example):
1. Create test plan in TestRail
2. Link each test case to requirement ID
3. Run tests via API
4. Auto-generate compliance report

```python
# Example: Link test to requirement
# TestRail API: Create test case run with requirement traceability
POST /api/v2/add_result_for_case/1/123
{
    "status_id": 1,  # passed
    "comment": "Verifies Req-002: Dependency ordering",
    "custom_requirement_id": "REQ-002"
}
```

### 7. LoadRunner Performance Integration

LoadRunner fits this project as the dedicated non-functional gate for the FastAPI endpoints:

| <sub>Endpoint</sub> | <sub>Suggested LoadRunner Transaction</sub> | <sub>Default SLA</sub> | <sub>Primary Assertion</sub> | <sub>Current Project Hook</sub> |
|---|---|---|---|---|
| <sub>`/api/v1/translate`</sub> | <sub>`translate`</sub> | <sub>250 ms</sub> | <sub>Median and p95 stay within SLA</sub> | <sub>Audit log writes `loadrunner` transaction summary</sub> |
| <sub>`/api/v1/translate-project`</sub> | <sub>`translate_project`</sub> | <sub>500 ms</sub> | <sub>Multi-file requests stay below release threshold</sub> | <sub>Audit log writes per-request performance budget status</sub> |
| <sub>`/api/v1/translate-requirements`</sub> | <sub>`translate_requirements`</sub> | <sub>250 ms</sub> | <sub>Requirements scaffolding stays responsive</sub> | <sub>Audit log writes Six Sigma-style CTQ metrics</sub> |

This repository now exposes LoadRunner-friendly transaction metadata in audit records:

```json
{
  "action": "translate",
  "latency_ms": 83.2,
  "performance_budget_ms": 250,
  "performance_status": "within_control",
  "loadrunner": {
    "transaction": "translate",
    "response_time_ms": 83.2,
    "sla_ms": 250,
    "passed": true
  }
}
```

That makes it straightforward to compare internal audit data with external LoadRunner runs and to use the same transaction names in performance dashboards.

### 7.1 Release Dashboard Endpoint

The service now includes a small read-only release dashboard endpoint at `/api/v1/audit-report`.

It aggregates the JSONL audit log into a single release-oriented summary:

| <sub>Dashboard Section</sub> | <sub>Aggregates</sub> | <sub>Why It Matters For Release Decisions</sub> |
|---|---|---|
| <sub>`summary`</sub> | <sub>Total requests, ok requests, blocked requests, unique actions</sub> | <sub>Quick go/no-go snapshot</sub> |
| <sub>`actions`</sub> | <sub>Per-endpoint request count, average latency, p95 latency, LoadRunner pass rate</sub> | <sub>Shows which endpoint is drifting</sub> |
| <sub>`performance`</sub> | <sub>Global average latency, p95 latency, performance status counts</sub> | <sub>Highlights SLA breaches and warning trends</sub> |
| <sub>`quality`</sub> | <sub>CTQ pass rates, average DPMO, sigma-band counts, control-state counts</sub> | <sub>Converts raw audit events into process-quality signals</sub> |

Example usage:

```bash
curl -H "Authorization: Bearer <token>" http://localhost:8000/api/v1/audit-report
```

Example response shape:

```json
{
  "summary": {
    "total_requests": 24,
    "ok_requests": 21,
    "blocked_requests": 3,
    "unique_actions": 3
  },
  "actions": {
    "translate": {
      "requests": 12,
      "avg_latency_ms": 85.4,
      "p95_latency_ms": 140.2,
      "loadrunner_pass_rate": 1.0
    }
  },
  "performance": {
    "avg_latency_ms": 91.7,
    "p95_latency_ms": 151.6,
    "performance_status_counts": {
      "within_control": 22,
      "warning": 1,
      "breach": 1
    },
    "loadrunner_pass_rate": 0.958
  },
  "quality": {
    "ctq_metrics": {
      "reliability": {
        "pass_count": 23,
        "total": 24,
        "pass_rate": 0.958
      }
    },
    "avg_dpmo": 13888.889,
    "sigma_band_counts": {
      "good": 20,
      "watch": 4
    },
    "control_state_counts": {
      "in_control": 21,
      "watch": 2,
      "out_of_control": 1
    }
  }
}
```

### 8. CI/CD Pipeline with All Tools (Complete Setup)

Recommended GitHub Actions workflow:

```yaml
name: End-to-End Quality & Security

on: [push, pull_request]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      # Linting & style
      - name: Lint with Pylint
        run: |
          pip install pylint
          pylint guardrails/ core/ api/ tools/ --fail-under=9.0
      
      # Security scanning
      - name: Bandit security scan
        run: |
          pip install bandit
          bandit -r . -ll --exclude tests/
      
      # Dependency audit
      - name: Check dependencies
        run: |
          pip install pip-audit
          pip-audit --fail-on high
      
      # Test execution
      - name: Run tests
        run: pytest --cov=guardrails --cov=core --cov-report=xml

      # Performance regression gate
      - name: Run LoadRunner suite
        if: env.LOADRUNNER_SCENARIO_ID != ''
        run: |
          echo "Trigger LoadRunner scenario $LOADRUNNER_SCENARIO_ID against /api/v1 endpoints"
      
      # Coverage upload
      - name: Upload coverage
        uses: codecov/codecov-action@v3
      
      # Mutation testing (optional, slower)
      - name: Mutation test guardrails
        run: |
          pip install mutmut
          mutmut run --paths-to-mutate=guardrails --tests-dir=tests
      
      # Quality gate (SonarQube)
      - name: SonarQube analysis
        if: env.SONAR_HOST_URL != ''
        run: |
          pip install sonarscan
          sonar-scanner -Dsonar.host.url=${{ secrets.SONAR_HOST_URL }} \
                       -Dsonar.login=${{ secrets.SONAR_TOKEN }}
```

### Testing Algorithm Matrix

| <sub>Algorithm / Technique</sub> | <sub>What It Does</sub> | <sub>Where It Appears In This Project</sub> | <sub>Why It Improves Confidence</sub> |
|---|---|---|---|
| <sub>**Topological sorting (Kahn)**</sub> | <sub>Orders dependent nodes safely</sub> | <sub>`tools/project_translator.py`, `tests/unit/test_topological_sort.py`</sub> | <sub>Prevents subclass-before-base translation defects</sub> |
| <sub>**Boundary value analysis**</sub> | <sub>Hits min/max and edge inputs</sub> | <sub>`tests/adversarial/test_boundary_conditions.py`</sub> | <sub>Finds off-by-one and empty-input failures quickly</sub> |
| <sub>**Equivalence partitioning**</sub> | <sub>Tests one representative per input class</sub> | <sub>Guardrail and malformed-input tests</sub> | <sub>Keeps coverage broad without exploding test count</sub> |
| <sub>**Decision-table testing**</sub> | <sub>Covers combinations of conditions and outcomes</sub> | <sub>RBAC and forbidden-pattern tests</sub> | <sub>Ensures policy combinations do not create gaps</sub> |
| <sub>**State-transition testing**</sub> | <sub>Verifies behavior across state changes</sub> | <sub>Audit trail blocked/allowed request scenarios</sub> | <sub>Confirms system reacts correctly as request status changes</sub> |
| <sub>**Cycle detection**</sub> | <sub>Detects unsortable dependency graphs</sub> | <sub>`tests/adversarial/test_circular_dependencies.py`</sub> | <sub>Verifies graceful degradation on invalid project graphs</sub> |
| <sub>**Mutation testing**</sub> | <sub>Injects fake bugs to measure test strength</sub> | <sub>Documented via `mutmut` / Stryker integration path</sub> | <sub>Confirms tests fail when logic is wrong</sub> |
| <sub>**Load testing**</sub> | <sub>Measures latency and throughput under concurrency</sub> | <sub>LoadRunner integration and audit metrics</sub> | <sub>Protects release readiness under realistic traffic</sub> |
| <sub>**Risk-based prioritization**</sub> | <sub>Focuses effort on highest-risk paths</sub> | <sub>Negative, adversarial, and auth tests</sub> | <sub>Keeps security-critical paths heavily defended</sub> |
| <sub>**Pairwise / combinatorial sampling**</sub> | <sub>Reduces huge input combinations to meaningful pairs</sub> | <sub>Recommended next step for API option matrices</sub> | <sub>Expands coverage efficiently for future input flags</sub> |

### Six Sigma and Process Quality Matrix

| <sub>Six Sigma Idea</sub> | <sub>Meaning In Plain Terms</sub> | <sub>Project Implementation</sub> | <sub>Evidence / Metric</sub> |
|---|---|---|---|
| <sub>**CTQ (Critical to Quality)**</sub> | <sub>The small set of outcomes that must go right</sub> | <sub>Audit records now track latency, reliability, safety, traceability</sub> | <sub>`ctq_metrics` in audit log</sub> |
| <sub>**DMAIC**</sub> | <sub>Define, Measure, Analyze, Improve, Control loop</sub> | <sub>README traceability + tests + audit metrics + quality gates</sub> | <sub>Requirements tables, tests, and audit trail</sub> |
| <sub>**DPMO**</sub> | <sub>Defects per million opportunities</sub> | <sub>Quality snapshot computes DPMO per request</sub> | <sub>`six_sigma.dpmo` in audit log</sub> |
| <sub>**Control state**</sub> | <sub>Is the process stable or drifting?</sub> | <sub>Requests classified as `in_control`, `watch`, or `out_of_control`</sub> | <sub>`six_sigma.control_state`</sub> |
| <sub>**Performance control limits**</sub> | <sub>Expected latency window before escalation</sub> | <sub>Per-endpoint SLA budgets in env and audit metrics</sub> | <sub>`performance_budget_ms`, `performance_status`</sub> |
| <sub>**FMEA mindset**</sub> | <sub>Rank likely failures before release</sub> | <sub>Negative/adversarial suites focus on auth, injection, model lock, egress</sub> | <sub>Security-focused test groups</sub> |
| <sub>**Voice of customer / CTQ translation**</sub> | <sub>Convert user needs into measurable gates</sub> | <sub>README requirement tables map behavior to tests and tooling</sub> | <sub>Traceability matrices</sub> |
| <sub>**Continuous improvement**</sub> | <sub>Use data from each run to tighten the process</sub> | <sub>Audit + coverage + static analysis + performance gates</sub> | <sub>CI pipeline and audit summaries</sub> |

<p align="right">(<a href="#top">back to top</a>)</p>

## Scientific and Computer Science Algorithm Catalog

This section catalogs established computer science and mathematical algorithms that apply directly to the Java-to-Python translation pipeline, audit trail, guardrails, and quality metrics implemented in this project. Each algorithm is linked to the project area it improves.

### Graph Theory and Dependency Analysis Algorithms

<small>

| <sub>Algorithm</sub> | <sub>What It Is</sub> | <sub>Most Common Use</sub> | <sub>Why It Should Be Used</sub> | <sub>How It Helps This Project</sub> | <sub>When Not To Use</sub> |
|---|---|---|---|---|---|
| <sub>Kahn's (implemented)</sub> | <sub>In-degree based topological sort for DAGs</sub> | <sub>Build order resolution, dependency scheduling</sub> | <sub>Deterministic ordering and clear cycle detection when no zero in-degree node remains</sub> | <sub>Already used to order Java classes before translation so base classes are processed before dependents</sub> | <sub>Not for weighted path problems or graphs that are not DAG-like</sub> |
| <sub>Tarjan's SCC</sub> | <sub>One-pass DFS algorithm that finds all strongly connected components</sub> | <sub>Cycle grouping in directed graphs, compilers, package analyzers</sub> | <sub>Linear-time cycle group discovery and reverse-topological SCC output</sub> | <sub>Can report all dependency cycles at once with grouped diagnostics for project translation failures</sub> | <sub>Not needed for tiny graphs where simple cycle-exists checks are enough</sub> |
| <sub>Kosaraju's SCC</sub> | <sub>Two-pass DFS SCC algorithm over graph and reversed graph</sub> | <sub>SCC extraction when implementation simplicity is preferred</sub> | <sub>Easy to reason about and verify for correctness</sub> | <sub>Alternate SCC implementation for cross-validating cycle group results from Tarjan</sub> | <sub>Less ideal when memory access to reverse graph is costly or graph is streaming</sub> |
| <sub>DFS/BFS</sub> | <sub>Fundamental graph traversals for depth or level exploration</sub> | <sub>Reachability, component discovery, shortest unweighted paths (BFS)</sub> | <sub>Foundational and fast, useful in almost every graph pipeline</sub> | <sub>DFS supports dependency walk and cycle heuristics; BFS can identify translation batches by level</sub> | <sub>Not enough alone when you need weighted optimization, SCC grouping, or formal ordering guarantees</sub> |
| <sub>Dijkstra</sub> | <sub>Shortest-path algorithm for non-negative weighted graphs</sub> | <sub>Routing, minimum cost path, critical path scoring</sub> | <sub>Finds best path under weighted constraints efficiently</sub> | <sub>Can prioritize translation sequence by cost/risk weights (complexity, blast radius, module criticality)</sub> | <sub>Not for negative edge weights, where Bellman-Ford style methods are required</sub> |
| <sub>Floyd-Warshall</sub> | <sub>Dynamic programming for all-pairs shortest paths</sub> | <sub>Dense graph all-pairs analysis, transitive reachability</sub> | <sub>Gives full matrix visibility into every pair relationship</sub> | <sub>Useful for full dependency impact maps and change blast-radius analysis</sub> | <sub>Avoid on large sparse graphs due to cubic cost</sub> |
| <sub>Union-Find</sub> | <sub>Disjoint-set structure with union/find operations</sub> | <sub>Connectivity checks, incremental grouping, Kruskal-like workflows</sub> | <sub>Very fast near constant-time merges and membership checks</sub> | <sub>Can speed incremental dependency ingestion and fast connectivity sanity checks before deeper analysis</sub> | <sub>Not suitable for directed SCC semantics or ordered traversal outputs</sub> |

</small>

### Code Analysis and Transformation

<small>

| <sub>Algorithm</sub> | <sub>What It Is</sub> | <sub>Most Common Use</sub> | <sub>Why It Should Be Used</sub> | <sub>How It Helps This Project</sub> | <sub>When Not To Use</sub> |
|---|---|---|---|---|---|
| <sub>AST Traversal (implemented)</sub> | <sub>Tree walk over parsed syntax nodes</sub> | <sub>Compilers, linters, refactoring, static analyzers</sub> | <sub>Preserves structural meaning better than regex parsing</sub> | <sub>Already powers Java structure extraction for classes/imports/method signatures</sub> | <sub>Not for runtime behavior reasoning without control/data flow context</sub> |
| <sub>Tree Edit Distance (Zhang-Shasha)</sub> | <sub>Minimum edit cost between two trees</sub> | <sub>AST diffing, clone analysis, migration similarity checks</sub> | <sub>Captures structural differences not visible in plain text diff</sub> | <sub>Can score Java vs translated Python AST fidelity for stronger parity evidence</sub> | <sub>Avoid for very large trees in hot paths due to higher compute cost</sub> |
| <sub>CFG</sub> | <sub>Graph model of possible execution paths in a function/method</sub> | <sub>Dead code detection, path analysis, coverage planning</sub> | <sub>Exposes branch structure and reachability explicitly</sub> | <sub>Can verify translated Python keeps equivalent branch reachability vs Java</sub> | <sub>Not needed for simple straight-line code with no branching</sub> |
| <sub>Data-Flow Analysis</sub> | <sub>Tracks definitions, uses, and propagation of values/types</sub> | <sub>Compiler optimization, bug finding, security checks</sub> | <sub>Detects misuse and propagation mistakes early</sub> | <sub>Can validate Java type/variable semantics survive mapping into Python</sub> | <sub>Avoid when analysis precision cost exceeds value for trivial modules</sub> |
| <sub>Program Slicing</sub> | <sub>Extracts statements relevant to a variable/output criterion</sub> | <sub>Debugging, comprehension, targeted verification</sub> | <sub>Reduces analysis scope and noise</sub> | <sub>Isolates only code affecting a translated output to speed parity root-cause analysis</sub> | <sub>Not ideal when holistic system interactions are the real issue</sub> |
| <sub>Taint Analysis (implemented conceptually)</sub> | <sub>Marks untrusted input and tracks flow to sensitive sinks</sub> | <sub>Security validation, injection prevention</sub> | <sub>Directly maps to security risk pathways</sub> | <sub>Supports guardrail hardening by tracing untrusted request data through translation pipeline</sub> | <sub>Not useful when all inputs are already trusted and isolated</sub> |
| <sub>Hindley-Milner Type Inference</sub> | <sub>Unification-based static type inference</sub> | <sub>Functional languages, inferred typing systems</sub> | <sub>Improves correctness with less manual annotation</sub> | <sub>Could auto-suggest Python type hints from Java source semantics</sub> | <sub>Not a fit where dynamic/runtime types dominate behavior</sub> |
| <sub>Abstract Interpretation</sub> | <sub>Sound approximation of program states over abstract domains</sub> | <sub>Static verification and bug class elimination</sub> | <sub>Can prove classes of errors without executing code</sub> | <sub>Can add formal assurance on translated output safety properties</sub> | <sub>Avoid where exact concrete behavior is mandatory and approximation is too coarse</sub> |

</small>

### Pattern Matching and Security

<small>

| <sub>Algorithm</sub> | <sub>What It Is</sub> | <sub>Most Common Use</sub> | <sub>Why It Should Be Used</sub> | <sub>How It Helps This Project</sub> | <sub>When Not To Use</sub> |
|---|---|---|---|---|---|
| <sub>Aho-Corasick</sub> | <sub>Trie + failure-link automaton for multi-pattern search</sub> | <sub>IDS signatures, malware scanning, keyword dictionaries</sub> | <sub>Finds all patterns in one pass efficiently</sub> | <sub>Can replace sequential guardrail regex checks with one multi-pattern scanner for injection/secrets</sub> | <sub>Not ideal for complex contextual patterns better handled by full parsers or regex engines</sub> |
| <sub>Rabin-Karp</sub> | <sub>Rolling-hash string matching approach</sub> | <sub>Plagiarism/clone detection, multiple substring checks</sub> | <sub>Fast average matching and convenient window hashing</sub> | <sub>Can detect repeated risky snippets or clone patterns across translated outputs</sub> | <sub>Avoid when hash collision handling overhead or exact single-pattern speed is critical</sub> |
| <sub>Boyer-Moore</sub> | <sub>Heuristic skip-based exact pattern matcher</sub> | <sub>Fast exact search in large text</sub> | <sub>Often sublinear average performance for single pattern</sub> | <sub>Useful for fast scanning of one high-priority forbidden token/signature</sub> | <sub>Not for many patterns at once; Aho-Corasick is better there</sub> |
| <sub>Bloom Filter</sub> | <sub>Probabilistic membership structure with false positives only</sub> | <sub>Caching, prefiltering, dedupe prechecks</sub> | <sub>Very memory-efficient and fast precheck stage</sub> | <sub>Can fast-reject obviously safe payloads before expensive deep scans</sub> | <sub>Not for workflows requiring zero false positives and exact membership</sub> |
| <sub>Levenshtein Distance</sub> | <sub>Edit-distance metric between strings</sub> | <sub>Fuzzy matching, near-duplicate detection, typo tolerance</sub> | <sub>Quantifies similarity robustly</sub> | <sub>Can score translation drift and flag suspiciously divergent output from expected behavior/text</sub> | <sub>Avoid for strict semantic equivalence judgments without structural context</sub> |

</small>

### Formal Verification and Correctness

<small>

| <sub>Algorithm</sub> | <sub>What It Is</sub> | <sub>Most Common Use</sub> | <sub>Why It Should Be Used</sub> | <sub>How It Helps This Project</sub> | <sub>When Not To Use</sub> |
|---|---|---|---|---|---|
| <sub>Model Checking</sub> | <sub>Exhaustive state-space verification against temporal properties</sub> | <sub>Protocol verification, safety-critical policy checks</sub> | <sub>Finds counterexamples rigorously</sub> | <sub>Can prove RBAC and policy-lock invariants over request state transitions</sub> | <sub>Avoid for very large unconstrained state spaces without abstraction</sub> |
| <sub>Symbolic Execution</sub> | <sub>Executes paths with symbolic values and constraints</sub> | <sub>Path discovery, bug finding, test generation</sub> | <sub>Reaches edge paths hard to hit with manual tests</sub> | <sub>Can generate adversarial API vectors to stress translation and guardrails</sub> | <sub>Not ideal when path explosion makes runtime impractical</sub> |
| <sub>Concolic Testing</sub> | <sub>Concrete execution guided by symbolic constraints</sub> | <sub>Automated test input generation</sub> | <sub>Practical compromise between full symbolic and random testing</sub> | <sub>Can expand coverage for translation endpoints with targeted boundary/path inputs</sub> | <sub>Avoid when harness constraints are too expensive to maintain</sub> |
| <sub>Hoare Logic</sub> | <sub>Pre/postcondition proof framework for program correctness</sub> | <sub>Formal specs and proof-oriented correctness</sub> | <sub>Sharp contractual reasoning around invariants</sub> | <sub>Can specify and verify required behavior for dependency ordering and policy checks</sub> | <sub>Not needed where lightweight testing already provides enough assurance</sub> |
| <sub>Property-Based Testing</sub> | <sub>Randomized input generation checked against invariants</sub> | <sub>Invariant testing and edge-case exploration</sub> | <sub>Finds surprising cases that example-based tests miss</sub> | <sub>Can stress graph ordering and parity invariants over large random input spaces</sub> | <sub>Avoid when properties are weakly defined or nondeterministic outputs are expected</sub> |

</small>

### Software Metrics

<small>

| <sub>Algorithm</sub> | <sub>What It Is</sub> | <sub>Most Common Use</sub> | <sub>Why It Should Be Used</sub> | <sub>How It Helps This Project</sub> | <sub>When Not To Use</sub> |
|---|---|---|---|---|---|
| <sub>McCabe Cyclomatic Complexity</sub> | <sub>Branch/path complexity metric from control flow</sub> | <sub>Test planning and maintainability risk scoring</sub> | <sub>Correlates complexity with defect and testing effort</sub> | <sub>Can drive risk-based test intensity on translated functions/classes</sub> | <sub>Not as a sole quality signal without context</sub> |
| <sub>Halstead Metrics</sub> | <sub>Operator/operand based software volume and effort metrics</sub> | <sub>Productivity and maintainability analysis</sub> | <sub>Gives a language-agnostic complexity lens</sub> | <sub>Can compare source vs translated code inflation and detect complexity bloat</sub> | <sub>Avoid as hard pass/fail gates in isolation</sub> |
| <sub>Maintainability Index</sub> | <sub>Composite maintainability score from complexity/volume/LOC</sub> | <sub>Portfolio-level code health tracking</sub> | <sub>Easy high-level signal for triage</sub> | <sub>Can prioritize translated files for manual review when score degrades</sub> | <sub>Not reliable for very small files or generated code alone</sub> |
| <sub>Fan-In/Fan-Out</sub> | <sub>Counts inbound and outbound dependency edges</sub> | <sub>Architecture coupling analysis</sub> | <sub>Highlights hotspots and blast-radius risk</sub> | <sub>Can prioritize high fan-in classes for stricter parity and regression checks</sub> | <sub>Not needed for tiny low-coupling modules</sub> |

</small>

### Audit and Statistical Process Control

<small>

| <sub>Algorithm</sub> | <sub>What It Is</sub> | <sub>Most Common Use</sub> | <sub>Why It Should Be Used</sub> | <sub>How It Helps This Project</sub> | <sub>When Not To Use</sub> |
|---|---|---|---|---|---|
| <sub>Shewhart Control Charts (implemented baseline)</sub> | <sub>Control limits over time-series process metrics</sub> | <sub>Manufacturing and ops stability monitoring</sub> | <sub>Fast detection of obvious out-of-control behavior</sub> | <sub>Already aligns to audit control-state tracking for latency/quality drift</sub> | <sub>Less sensitive to small gradual drifts</sub> |
| <sub>CUSUM</sub> | <sub>Cumulative drift detector versus target mean</sub> | <sub>Early shift detection in process monitoring</sub> | <sub>Detects subtle persistent changes earlier than Shewhart</sub> | <sub>Can alert on slow latency degradation before SLA breach</sub> | <sub>Not for highly non-stationary streams without segmentation</sub> |
| <sub>EWMA</sub> | <sub>Exponentially weighted moving average trend estimator</sub> | <sub>Smoothed monitoring and anomaly trend tracking</sub> | <sub>Balances noise reduction with responsiveness</sub> | <sub>Can provide cleaner quality/latency trendlines in audit dashboards</sub> | <sub>Avoid if abrupt shifts are the only concern and lag is unacceptable</sub> |
| <sub>Z-Score Anomaly Detection</sub> | <sub>Standard deviation based outlier scoring</sub> | <sub>Basic anomaly and quality outlier flags</sub> | <sub>Simple, interpretable, low implementation cost</sub> | <sub>Can flag suspicious request records for investigation in near real-time</sub> | <sub>Not for heavy-tailed or non-Gaussian distributions without robust variants</sub> |
| <sub>Isolation Forest</sub> | <sub>Tree-ensemble unsupervised anomaly detector</sub> | <sub>Fraud, operations anomalies, multivariate outliers</sub> | <sub>Captures nonlinear multivariate anomalies well</sub> | <sub>Can detect odd combinations of role, latency, block-rate, and payload characteristics</sub> | <sub>Avoid for tiny datasets where model instability is high</sub> |
| <sub>Bayesian Inference</sub> | <sub>Posterior probability updating with evidence</sub> | <sub>Risk forecasting, decision support under uncertainty</sub> | <sub>Integrates prior knowledge and new evidence rigorously</sub> | <sub>Can estimate release risk from test outcomes plus historical defects</sub> | <sub>Not needed when deterministic thresholds are sufficient</sub> |
| <sub>Fisher's Exact Test</sub> | <sub>Exact significance test for contingency tables</sub> | <sub>Small sample proportion comparisons</sub> | <sub>Reliable p-values for low-count events</sub> | <sub>Can test whether blocked-request spikes are statistically significant</sub> | <sub>Avoid for large-sample cases where simpler approximations are fine</sub> |

</small>

### Test Coverage and Combinatorial

<small>

| <sub>Algorithm</sub> | <sub>What It Is</sub> | <sub>Most Common Use</sub> | <sub>Why It Should Be Used</sub> | <sub>How It Helps This Project</sub> | <sub>When Not To Use</sub> |
|---|---|---|---|---|---|
| <sub>IPOG</sub> | <sub>Covering-array generator for t-way combinations</sub> | <sub>Combinatorial API/config test design</sub> | <sub>Large coverage gains with far fewer cases than full Cartesian products</sub> | <sub>Can systematically cover role x endpoint x payload combinations with manageable test counts</sub> | <sub>Not necessary for very small parameter spaces</sub> |
| <sub>MC/DC Coverage</sub> | <sub>Criterion requiring each condition independently affect outcome</sub> | <sub>Safety-critical software verification</sub> | <sub>Strong decision-logic assurance with efficient test sets</sub> | <sub>Can harden guardrail and RBAC condition logic validation</sub> | <sub>Avoid as universal requirement for low-risk modules due to overhead</sub> |
| <sub>Coverage-Guided Fuzzing</sub> | <sub>Mutation fuzzing guided by code coverage feedback</sub> | <sub>Security hardening and crash discovery</sub> | <sub>Efficiently discovers deep parser/validation edge cases</sub> | <sub>Can stress translation endpoints with malformed/adversarial Java inputs</sub> | <sub>Not ideal where deterministic reproducibility and strict runtime budgets dominate</sub> |
| <sub>N-version/Differential Testing</sub> | <sub>Compare outputs across independent implementations</sub> | <sub>Compiler/runtime verification and migration confidence</sub> | <sub>Great at finding semantic mismatches</sub> | <sub>Can compare legacy Java oracle against translated Python outputs continuously</sub> | <sub>Not useful if all compared implementations share same defect source</sub> |

</small>

<p align="right">(<a href="#top">back to top</a>)</p>

### Legacy Java-to-Python Function Parity (Proof Tests)

The suite now includes proof-style parity tests that run the same function behavior in both legacy Java and translated Python and assert identical outputs for shared input vectors.

### What Is A Vector, Vectoring, And A Vector Runner?

In this repository, a **vector** means one structured test case: input values plus the expected output.

Example vector concept:
- Input: `base=5`, `multiplier=10`, `premium=true`
- Expected output: `75`

That single row is one vector. A vector file is a list of many such rows (normal, edge, and negative scenarios).

**Vectoring** is the testing approach where both runtimes (legacy Java and translated Python) are driven from that same shared vector dataset instead of hardcoded test values in multiple places.

Why vectoring is useful:
- Single source of truth for migration parity expectations
- Less duplicated test data across languages
- Easier reviews and audits of behavioral requirements
- Faster updates when business rules change

**Vector Runner** in this project:
- `LegacyCalculatorVectorRunner.java` reads the shared JSON vectors
- Executes the legacy Java function for each vector
- Emits per-case output (`id, actual, expected`) for parity checks

This is how we prove output equivalence:
1. Define vectors in shared JSON/CSV fixture files
2. Run legacy Java against those vectors
3. Run translated Python against those same vectors
4. Assert Java output equals Python output for each vector id

This pattern gives an explicit migration proof: same inputs, same outputs, across runtimes.

| <sub>Proof Test</sub> | <sub>What It Verifies</sub> | <sub>Location</sub> |
|---|---|---|
| <sub>Java fixture expected-value test</sub> | <sub>Legacy Java behavior is stable and explicit</sub> | <sub>`tests/correctness/test_legacy_java_python_equivalence.py`</sub> |
| <sub>Python fixture expected-value test</sub> | <sub>Translated Python behavior matches intended outputs</sub> | <sub>`tests/correctness/test_legacy_java_python_equivalence.py`</sub> |
| <sub>Cross-language equivalence test</sub> | <sub>Java output == Python output for the same inputs</sub> | <sub>`tests/correctness/test_legacy_java_python_equivalence.py`</sub> |

Fixture sources:
- `fixtures/java/simple/LegacyCalculator.java`
- `fixtures/java/simple/LegacyCalculatorVectorRunner.java`
- `fixtures/expected_python/legacy_calculator.py`
- `fixtures/vectors/legacy_calculator_vectors.json`
- `fixtures/vectors/legacy_calculator_vectors.csv`

### Shared Vector Baseline (Single Source Of Truth)

| <sub>Asset</sub> | <sub>Runtime Consumer</sub> | <sub>Purpose</sub> | <sub>Status</sub> |
|---|---|---|---|
| <sub>`legacy_calculator_vectors.json`</sub> | <sub>Python parity tests + Java vector runner</sub> | <sub>Canonical vector source (id, input, expected)</sub> | <sub>Implemented</sub> |
| <sub>`legacy_calculator_vectors.csv`</sub> | <sub>Optional import/export interoperability</sub> | <sub>Spreadsheet-friendly mirror for manual review</sub> | <sub>Implemented</sub> |
| <sub>`LegacyCalculatorVectorRunner.java`</sub> | <sub>Java runtime</sub> | <sub>Reads shared JSON vectors and evaluates legacy function</sub> | <sub>Implemented</sub> |
| <sub>`test_legacy_java_python_equivalence.py`</sub> | <sub>pytest</sub> | <sub>Parameterized cross-runtime parity assertions</sub> | <sub>Implemented</sub> |

### Tools That Already Support This Testing Pattern

| <sub>Tool</sub> | <sub>How It Helps With Java-to-Python Parity</sub> | <sub>Typical Use</sub> |
|---|---|---|
| <sub>`pytest` parameterized tests</sub> | <sub>Reuse the same vectors for both runtimes</sub> | <sub>Core parity assertions (implemented)</sub> |
| <sub>JUnit 5 parameterized tests</sub> | <sub>Capture legacy Java oracle outputs</sub> | <sub>Legacy baseline generation (recommended next)</sub> |
| <sub>ApprovalTests</sub> | <sub>Golden-master snapshot comparisons</sub> | <sub>Regression lock for legacy outputs (recommended next)</sub> |
| <sub>JSON/CSV test vectors</sub> | <sub>Runtime-agnostic shared inputs/outputs</sub> | <sub>Single source of truth for parity data (implemented)</sub> |
| <sub>Testcontainers</sub> | <sub>Reproducible Java runtime execution</sub> | <sub>Stable local runtime parity in isolated containers (recommended next)</sub> |

Practical recommendation: keep a shared vector file and run both Java and Python against it, treating Java output as the initial oracle during migration.

### Zero-Trust Solutions Matrix

| <sub>Zero-Trust Control</sub> | <sub>What It Means</sub> | <sub>Project Implementation</sub> | <sub>Evidence</sub> |
|---|---|---|---|
| <sub>Verify identity on every request</sub> | <sub>No implicit trust by network location</sub> | <sub>JWT verification + RBAC dependency checks in API routes</sub> | <sub>`tests/negative/test_rbac_enforcement.py`</sub> |
| <sub>Explicit policy decision per request</sub> | <sub>Each request must be allow/deny evaluated</sub> | <sub>Input guardrails, model lock, egress policy lock, blocked audit path</sub> | <sub>`tests/negative/test_model_blocking.py`, `tests/negative/test_egress_blocking.py`, `tests/adversarial/test_prompt_injection.py`</sub> |
| <sub>Least privilege access</sub> | <sub>Users only get required capabilities</sub> | <sub>Role-permission mapping with permission-scoped endpoints</sub> | <sub>`core/auth.py`, `tests/negative/test_rbac_enforcement.py`</sub> |
| <sub>Continuous verification</sub> | <sub>Runtime signals prove controls remain active</sub> | <sub>Audit report includes zero-trust rates, quality attestations, deny rate</sub> | <sub>`/api/v1/audit-report` zero-trust section</sub> |
| <sub>Assume breach + contain blast radius</sub> | <sub>Treat unsafe inputs as hostile by default</sub> | <sub>Block injection/secret payloads and sanitize audit records</sub> | <sub>`guardrails/input_guard.py`, `guardrails/output_guard.py`, `tests/integration/test_audit_trail.py`</sub> |

The release dashboard now includes a dedicated `zero_trust` section with:
- `posture`
- `identity_verification_rate`
- `policy_decision_rate`
- `continuous_verification_rate`
- `policy_deny_rate`

This makes zero-trust status measurable release-over-release instead of purely descriptive.

### Requirements-to-Implementation Mapping

| <sub>Requirement (README)</sub> | <sub>Test (pytest)</sub> | <sub>Security Check</sub> | <sub>Quality Gate</sub> | <sub>Coverage</sub> |
|---|---|---|---|---|
| <sub>"Guarantee base-before-subclass order"</sub> | <sub>test_topological_sort.py (16 tests)</sub> | <sub>Klocwork scan</sub> | <sub>SonarQube: no high issues</sub> | <sub>95%+ on project_translator.py</sub> |
| <sub>"Detect circular dependencies"</sub> | <sub>test_circular_dependencies.py (4 tests)</sub> | <sub>Bandit: no unsafe loops</sub> | <sub>No tech debt on Kahn logic</sub> | <sub>100% cycle path</sub> |
| <sub>"Block injection patterns"</sub> | <sub>test_prompt_injection.py (5 tests)</sub> | <sub>Klocwork CWE-89, CWE-95</sub> | <sub>SonarQube security hotspots</sub> | <sub>100% on input_guard patterns</sub> |
| <sub>"Redact secrets from output"</sub> | <sub>test_forbidden_patterns.py (4 tests)</sub> | <sub>Bandit hardcoding check</sub> | <sub>No credential leak in logs</sub> | <sub>100% on output_guard.redact()</sub> |
| <sub>"Enforce RBAC via JWT"</sub> | <sub>test_rbac_enforcement.py (4 tests)</sub> | <sub>Checkmarx token validation</sub> | <sub>Crypto best practices</sub> | <sub>100% on auth.py verify_token</sub> |
| <sub>"Policy lock for models/egress"</sub> | <sub>test_model_blocking.py (3 tests)</sub> | <sub>Klocwork: whitelist bypass</sub> | <sub>No bypass paths</sub> | <sub>100% on provider_lock.py</sub> |

This table is the **top-to-bottom traceability matrix:** each requirement has a test, security validation, and quality gate.

<p align="right">(<a href="#top">back to top</a>)</p>


```mermaid
pie title Test File Distribution by Marker Group
  "unit" : 5
  "integration" : 4
  "correctness" : 4
  "negative" : 4
  "adversarial" : 4
```

| <sub>Marker Group</sub> | <sub>Purpose</sub> | <sub>Key Benefit</sub> |
|---|---|---|
| <sub>unit</sub> | <sub>Algorithmic correctness for parsing/graph/order</sub> | <sub>Fast feedback on core logic</sub> |
| <sub>integration</sub> | <sub>API request/response and contract validation</sub> | <sub>Catches wiring and schema regressions</sub> |
| <sub>correctness</sub> | <sub>Python output structure and signature quality</sub> | <sub>Protects translation fidelity</sub> |
| <sub>negative</sub> | <sub>Policy and access-control enforcement</sub> | <sub>Prevents unsafe execution paths</sub> |
| <sub>adversarial</sub> | <sub>Injection and malformed input hardening</sub> | <sub>Reduces attack-surface risk</sub> |

<p align="right">(<a href="#top">back to top</a>)</p>

## Tool Compliance for Top Secret SCI/SCIF Regulated Environments

**Classification Criteria:**
- 🟢 **APPROVED**: Tool is explicitly approved for classified/SCI work, has required security certifications (ISO 27001, FedRAMP, etc.), commonly used in defense/government sectors, or is open-source with minimal attack surface.
- 🟡 **CONDITIONAL**: Tool can be used with specific restrictions (on-prem deployment only, special licensing, restricted data flow, etc.).
- 🔴 **NOT APPROVED**: Tool lacks required certifications, uses unapproved cloud storage, transmits classified data externally, or has known security concerns for SCI environments.

> [!CAUTION]
> All tools flagged as NOT APPROVED or CONDITIONAL must be reviewed by your security/compliance officer before use. Do not deploy tools flagged as NOT APPROVED in SCI/SCIF environments. CONDITIONAL tools require explicit variance/waiver documentation.

### Core Runtime & Test Framework Dependencies

| <sub>Tool</sub> | <sub>Version</sub> | <sub>Purpose</sub> | <sub>SCI/SCIF Status</sub> | <sub>Restrictions/Notes</sub> |
|---|---|---|---|---|
| <sub>**Python**</sub> | <sub>3.11+</sub> | <sub>Runtime interpreter</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, widely used in government. Requires system-level deployment controls.</sub> |
| <sub>**pytest**</sub> | <sub>8.0+</sub> | <sub>Test framework</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, MIT license. Standard in Python security testing. No external data transmission.</sub> |
| <sub>**pytest-asyncio**</sub> | <sub>0.23+</sub> | <sub>Async test support</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, BSD license. Minimal attack surface.</sub> |
| <sub>**httpx**</sub> | <sub>0.27+</sub> | <sub>HTTP client for API testing</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, BSD license. Used for in-process API testing only (no external calls).</sub> |
| <sub>**FastAPI**</sub> | <sub>0.136+</sub> | <sub>Web framework</sub> | <sub>🟡 **CONDITIONAL**</sub> | <sub>Open-source, MIT license. Requires hardened deployment configuration for SCI. Ensure all dependencies are audited. On-prem deployment only.</sub> |
| <sub>**cryptography**</sub> | <sub>42.0+</sub> | <sub>Cryptographic library</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, dual Apache/BSD license. NIST-standard algorithms. Actively maintained.</sub> |
| <sub>**PyJWT**</sub> | <sub>2.8+</sub> | <sub>JWT signing/verification</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, MIT license. Minimal, focused functionality.</sub> |
| <sub>**Pydantic**</sub> | <sub>2.9+</sub> | <sub>Data validation</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, MIT license. No external validation calls. Widely adopted in security projects.</sub> |
| <sub>**javalang**</sub> | <sub>0.13+</sub> | <sub>Java parser</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, BSD license. Local parsing only, no network access.</sub> |

### Static Analysis & Security Scanning Tools (SAST/SCA)

| <sub>Tool</sub> | <sub>Purpose</sub> | <sub>SCI/SCIF Status</sub> | <sub>Restrictions/Notes</sub> | <sub>Recommended?</sub> |
|---|---|---|---|---|
| <sub>**Klocwork** (Perforce)</sub> | <sub>SAST - vulnerabilities, code quality</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Enterprise tool explicitly used by aerospace/defense. ISO 27001 certified. TÜV-SÜD certified. Commercial license required.</sub> | <sub>✅ **YES** - Preferred for classified environments</sub> |
| <sub>**SonarQube**</sub> | <sub>Code quality & maintainability</sub> | <sub>🟡 **CONDITIONAL**</sub> | <sub>On-prem deployment: **APPROVED**. Cloud (SonarCloud): **NOT APPROVED**. Requires air-gapped or internal-only instance.</sub> | <sub>⚠️ On-prem only</sub> |
| <sub>**Checkmarx** (SAST)</sub> | <sub>Enterprise vulnerability scanning</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Explicitly targets government/defense. Supports on-prem. Commercial license required.</sub> | <sub>✅ **YES** - Enterprise-grade SAST</sub> |
| <sub>**Coverity** (Synopsys)</sub> | <sub>Deep static analysis</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Defense/aerospace standard tool. Commercial license required. Supports on-prem deployment.</sub> | <sub>✅ **YES** - Advanced static analysis</sub> |
| <sub>**Bandit**</sub> | <sub>Python-specific security scanning</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, Apache 2.0 license. Lightweight, local execution only.</sub> | <sub>✅ **YES** - Lightweight pre-commit check</sub> |
| <sub>**Pylint**</sub> | <sub>Python linting & style</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, GPL license. No external calls. Standard in Python ecosystem.</sub> | <sub>✅ **YES** - Pre-commit linting</sub> |
| <sub>**pip-audit**</sub> | <sub>Python dependency vulnerability scanning</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, MIT license. Local scanning, no remote calls by default.</sub> | <sub>✅ **YES** - Lightweight dependency audit</sub> |
| <sub>**OWASP Dependency-Check**</sub> | <sub>Dependency vulnerability scanner</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, Apache 2.0 license. Can run air-gapped with offline DB.</sub> | <sub>✅ **YES** - Comprehensive SCA</sub> |
| <sub>**Black Duck** (Synopsys)</sub> | <sub>License & composition analysis</sub> | <sub>🟡 **CONDITIONAL**</sub> | <sub>Commercial tool with on-prem option. Requires licensing agreement for classified use.</sub> | <sub>⚠️ On-prem with variance</sub> |
| <sub>**Snyk**</sub> | <sub>Dependency scanning SaaS</sub> | <sub>🔴 **NOT APPROVED**</sub> | <sub>Cloud-based SaaS. Data transmission to external service prohibited for SCI. Unapproved for classified use.</sub> | <sub>❌ **NO** - Do not use</sub> |

### Testing & Performance Measurement Tools

| <sub>Tool</sub> | <sub>Purpose</sub> | <sub>SCI/SCIF Status</sub> | <sub>Restrictions/Notes</sub> | <sub>Recommended?</sub> |
|---|---|---|---|---|
| <sub>**pytest-cov**</sub> | <sub>Code coverage measurement</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, BSD license. Local execution only. Generates coverage reports.</sub> | <sub>✅ **YES** - Essential for V&V</sub> |
| <sub>**Codecov**</sub> | <sub>Coverage tracking SaaS</sub> | <sub>🔴 **NOT APPROVED**</sub> | <sub>Cloud-based service. Transmits coverage data to external servers. Not approved for SCI environments.</sub> | <sub>❌ **NO** - Do not use</sub> |
| <sub>**Datadog**</sub> | <sub>APM & monitoring SaaS</sub> | <sub>🔴 **NOT APPROVED**</sub> | <sub>Cloud SaaS. Continuous data transmission to external servers. Classified data cannot be sent to Datadog.</sub> | <sub>❌ **NO** - Do not use</sub> |
| <sub>**LoadRunner** (Micro Focus/OpenText)</sub> | <sub>Performance & load testing</sub> | <sub>🟡 **CONDITIONAL**</sub> | <sub>On-prem/self-hosted: **APPROVED** with proper security hardening. Cloud version: **NOT APPROVED**. Commercial license required.</sub> | <sub>⚠️ On-prem only</sub> |
| <sub>**Stryker**</sub> | <sub>Mutation testing (Python/Java)</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, Apache 2.0 license. Runs locally, no external calls.</sub> | <sub>✅ **YES** - Test quality verification</sub> |
| <sub>**PIT**</sub> | <sub>Mutation testing for Java bytecode</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, Apache 2.0 license. Local execution only.</sub> | <sub>✅ **YES** - For Java parity testing</sub> |

### Requirements Traceability & Test Management Tools

| <sub>Tool</sub> | <sub>Purpose</sub> | <sub>SCI/SCIF Status</sub> | <sub>Restrictions/Notes</sub> | <sub>Recommended?</sub> |
|---|---|---|---|---|
| <sub>**TestRail**</sub> | <sub>Test management & traceability</sub> | <sub>🟡 **CONDITIONAL**</sub> | <sub>Self-hosted/on-prem: **APPROVED** with proper security controls. Cloud version: **NOT APPROVED**. Proprietary, commercial license.</sub> | <sub>⚠️ On-prem with security review</sub> |
| <sub>**Jira Xray**</sub> | <sub>Test management within Jira</sub> | <sub>🟡 **CONDITIONAL**</sub> | <sub>On-prem Jira: **APPROVED**. Cloud Jira: **NOT APPROVED** for SCI data. Proprietary plugin, commercial license.</sub> | <sub>⚠️ On-prem only</sub> |
| <sub>**Azure DevOps Test Plans**</sub> | <sub>Requirements & test traceability</sub> | <sub>🟡 **CONDITIONAL**</sub> | <sub>On-prem: **APPROVED** (requires Azure DevOps Server). Cloud (azure.com): **NOT APPROVED** for SCI.</sub> | <sub>⚠️ On-prem only</sub> |
| <sub>**ReqIF Editor**</sub> | <sub>Requirements interchange format</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, EPL license. Local file-based tool, no external connections.</sub> | <sub>✅ **YES** - For requirements management</sub> |

### DevOps & Continuous Integration (CI/CD)

| <sub>Tool</sub> | <sub>Purpose</sub> | <sub>SCI/SCIF Status</sub> | <sub>Restrictions/Notes</sub> | <sub>Recommended?</sub> |
|---|---|---|---|---|
| <sub>**GitHub Actions**</sub> | <sub>Cloud-hosted CI/CD</sub> | <sub>🔴 **NOT APPROVED**</sub> | <sub>Cloud-hosted service. Builds and artifacts transmitted to GitHub servers. Not approved for SCI code/data.</sub> | <sub>❌ **NO** - Use on-prem CI/CD</sub> |
| <sub>**Jenkins**</sub> | <sub>On-prem CI/CD automation</sub> | <sub>🟢 **APPROVED**</sub> | <sub>Open-source, MIT license. Can be air-gapped or on-prem only. Widely used in government.</sub> | <sub>✅ **YES** - Preferred CI/CD for SCI</sub> |
| <sub>**GitLab CI** (Cloud)</sub> | <sub>Cloud-hosted CI/CD</sub> | <sub>🔴 **NOT APPROVED**</sub> | <sub>Cloud-hosted. Not approved for SCI code transmission.</sub> | <sub>❌ **NO** - Use on-prem option</sub> |
| <sub>**GitLab CI** (Self-Hosted)</sub> | <sub>Self-hosted CI/CD</sub> | <sub>🟡 **CONDITIONAL**</sub> | <sub>On-prem deployment: **APPROVED** with proper air-gapping. Proprietary core, open-source options available.</sub> | <sub>⚠️ On-prem with security review</sub> |

### Summary: Compliance Status by Category

| <sub>Category</sub> | <sub>Approved Count</sub> | <sub>Conditional Count</sub> | <sub>Not Approved Count</sub> | <sub>Recommendation</sub> |
|---|---|---|---|---|
| <sub>**Core Dependencies**</sub> | <sub>8/8</sub> | <sub>1</sub> | <sub>0</sub> | <sub>Use all core deps. Harden FastAPI deployment.</sub> |
| <sub>**Static Analysis (SAST/SCA)**</sub> | <sub>5/9</sub> | <sub>2</sub> | <sub>2</sub> | <sub>Use Klocwork, Checkmarx, Coverity as primary SAST. Avoid Snyk cloud.</sub> |
| <sub>**Testing & Performance**</sub> | <sub>4/6</sub> | <sub>1</sub> | <sub>1</sub> | <sub>Use pytest-cov and mutation testing. Avoid Codecov/Datadog cloud.</sub> |
| <sub>**Requirements & Test Mgmt**</sub> | <sub>1/4</sub> | <sub>3</sub> | <sub>0</sub> | <sub>Use ReqIF or on-prem TestRail/Jira. Avoid cloud services.</sub> |
| <sub>**CI/CD**</sub> | <sub>1/4</sub> | <sub>1</sub> | <sub>2</sub> | <sub>Use Jenkins on-prem. Avoid GitHub Actions and cloud CI.</sub> |
| <sub>**TOTAL**</sub> | <sub>19/31</sub> | <sub>8/31</sub> | <sub>5/31</sub> | <sub>**Buildable with APPROVED tools. CONDITIONAL tools need variance.**</sub> |

### Deployment Guidelines for SCI/SCIF Environments

**For APPROVED Tools:**
- No additional review needed.
- Deploy using standard security hardening practices.
- Ensure all infrastructure is on-prem and air-gapped from external networks.

**For CONDITIONAL Tools:**
- Requires security/compliance officer review and variance documentation.
- Must be deployed on-prem (not cloud).
- Ensure all data remains within security boundary.
- Document any external dependencies or data transmission.

**For NOT APPROVED Tools:**
- **DO NOT DEPLOY** in SCI/SCIF environments.
- Seek alternative APPROVED tools.
- Escalate to program security office if no alternative exists.

### Migration Recommendations

If you are currently using NOT APPROVED tools:

| <sub>Current Tool</sub> | <sub>Reason Not Approved</sub> | <sub>APPROVED Alternative</sub> |
|---|---|---|
| <sub>**Codecov**</sub> | <sub>Cloud SaaS, external data transmission</sub> | <sub>Use local pytest-cov + local artifact storage</sub> |
| <sub>**Datadog**</sub> | <sub>Cloud SaaS, continuous monitoring</sub> | <sub>Use on-prem ELK, Grafana, or Prometheus stack</sub> |
| <sub>**Snyk**</sub> | <sub>Cloud SaaS, external scanning</sub> | <sub>Use OWASP Dependency-Check (on-prem) + Bandit</sub> |
| <sub>**GitHub Actions**</sub> | <sub>Cloud CI/CD</sub> | <sub>Use Jenkins on-prem or GitLab self-hosted</sub> |
| <sub>**SonarCloud**</sub> | <sub>Cloud SaaS</sub> | <sub>Use SonarQube on-prem instance</sub> |

<p align="right">(<a href="#top">back to top</a>)</p>

## Setup and Installation

Prerequisites:

- Python 3.11+
- Access to the orchestrator source path expected by `conftest.py`

Install:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Optional local env file:

```bash
cp .env.example .env
```

Quick validation:

```bash
pytest --collect-only -q
```

<p align="right">(<a href="#top">back to top</a>)</p>

## Usage

Run full suite:

```bash
pytest -q
```

Run by concern:

```bash
pytest -m unit -q
pytest -m integration -q
pytest -m correctness -q
pytest -m negative -q
pytest -m adversarial -q
```

Focused debugging flow:

1. Install dependencies.
2. Run the relevant marker group.
3. Use `-k` to isolate failing behavior.
4. Re-run the same slice to confirm regression closure.

```bash
pytest -m integration -k dependency_order -q
```

> [!TIP]
> For long local runs, use <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop gracefully and keep the latest failure summary.

<p align="right">(<a href="#top">back to top</a>)</p>

## Roadmap

```mermaid
gantt
  title Verification Roadmap
  dateFormat  YYYY-MM-DD
  section Core
  Parser and ordering guarantees            :done, r1, 2026-01-01, 2026-02-20
  section Security
  RBAC and guardrail hardening              :active, r2, 2026-02-21, 2026-05-30
  section Expansion
  Coverage growth and mutation checks       :r3, 2026-06-01, 2026-09-01
```

| <sub>Phase</sub> | <sub>Goals</sub> | <sub>Target</sub> | <sub>Status</sub> |
|---|---|---|---|
| <sub>Core</sub> | <sub>Preserve dependency and translation order correctness</sub> | <sub>Q1 2026</sub> | <sub>Complete</sub> |
| <sub>Security</sub> | <sub>Broaden adversarial and RBAC scenarios</sub> | <sub>Q2 2026</sub> | <sub>In progress</sub> |
| <sub>Expansion</sub> | <sub>Add mutation testing and richer fixture corpora</sub> | <sub>Q3 2026</sub> | <sub>Planned</sub> |

<p align="right">(<a href="#top">back to top</a>)</p>

## Contributing

See `CONTRIBUTING.md` for workflow and test expectations.

<details>
<summary>Quality checklist for pull requests</summary>

- Add or update tests for each behavior change.
- Preserve dependency-order invariants in project translation paths.
- Keep fixtures deterministic and security-safe.
- Run targeted marker groups plus a full suite pass before opening a PR.

</details>

<p align="right">(<a href="#top">back to top</a>)</p>

## License

This project is licensed under the MIT License. See `LICENSE` for details.

<p align="right">(<a href="#top">back to top</a>)</p>