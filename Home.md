> [!CAUTION]
> This is a work in progress!

# AC/DC Model - Consolidated Principles

**Document Purpose:** This document consolidates all unique principles from three source documents, classifies them by category, identifies points of difference, and provides analysis of prioritization and applicability.

**Source Documents:**
1. `AC___DC_Principles.md` - Scope principles focused on modeling approach
2. `Model_PRINCIPLES.md` - Guiding principles (GP-1 through GP-8) 
3. `Principles.md` - Foundational definitions, goals, and rationale

**Consolidation Date:** 2025-12-09

**Status:** CONSOLIDATED - OPEN FOR REVIEW

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Classification Framework](#classification-framework)
3. [Consolidated Principles](#consolidated-principles)
   - [Category A: Architectural Principles](#category-a-architectural-principles)
   - [Category B: Data & Analysis Integrity Principles](#category-b-data--analysis-integrity-principles)
   - [Category C: Standards Compliance Principles](#category-c-standards-compliance-principles)
   - [Category D: Design Philosophy Principles](#category-d-design-philosophy-principles)
   - [Category E: Operational Principles](#category-e-operational-principles)
4. [Points of Difference Analysis](#points-of-difference-analysis)
5. [Prioritization Analysis](#prioritization-analysis)
6. [Applicability Analysis](#applicability-analysis)
7. [Questions for Clarification](#questions-for-clarification)
8. [Appendix: Source Mapping](#appendix-source-mapping)

---

## Executive Summary

This consolidation identifies **24 unique principles** across three source documents:
- **8 formal Guiding Principles (GP-1 through GP-8)** from Model_PRINCIPLES.md
- **16 additional scope and design principles** from AC___DC_Principles.md and Principles.md

The principles fall into 5 major categories:
1. **Architectural** (7 principles) - Structure and organization
2. **Data & Analysis Integrity** (5 principles) - Reproducibility and quality
3. **Standards Compliance** (4 principles) - Regulatory and industry alignment
4. **Design Philosophy** (4 principles) - Guiding philosophies
5. **Operational** (4 principles) - Implementation and usage

**Key Differences Identified:**
- Terminology variations (slice vs context, reified concept)
- Modeling approach questions (method-first vs concept-first)
- Layer definitions (conceptual/implementation vs three-layer architecture)
- Scope boundaries (what's in vs out of AC/DC model)

---

## Classification Framework

Principles are classified into 5 categories based on their primary concern:

| Category | Focus | Priority Level |
|----------|-------|----------------|
| **A: Architectural** | Structure, layers, dependencies | CRITICAL |
| **B: Data & Analysis Integrity** | Reproducibility, traceability, quality | CRITICAL |
| **C: Standards Compliance** | CDISC, regulatory, ICH | CRITICAL |
| **D: Design Philosophy** | Guiding values and approaches | FOUNDATIONAL |
| **E: Operational** | Tools, implementation, usage | SUPPORTING |

---

## Consolidated Principles

### Category A: Architectural Principles

These principles define the fundamental structure and organization of the AC/DC metamodel.

---

#### **A1: Layered Architecture with Unidirectional Dependencies**

**Source:** Model_PRINCIPLES.md (GP-1), AC___DC_Principles.md (SP-1)

**Statement:** The AC/DC metamodel SHALL maintain strict separation between layers with unidirectional dependency flow.

**Three-Layer Structure:**
- **Concepts (Bottom Layer):** Abstract definitions of biomedical, derivation, and analysis concepts
- **Structures (Middle Layer):** Concrete data organization (dimensions, measures, attributes, cubes)
- **Derivations (Top Layer):** Transformations and presentations (slices, methods, displays)

**Dependency Flow:**
```
Derivations → Structures → Concepts
       (depend_on)   (depend_on)
```

**Rules:**
1. Concepts SHALL NOT reference structures or derivations
2. Structures SHALL ONLY reference concepts, NOT derivations
3. Derivations MAY reference both structures and concepts
4. Elements must belong to exactly one layer

**Rationale:**
- Clear separation of concerns
- Independent verification of each layer
- Reusability across analyses
- No circular dependencies
- Maintainability

**Priority:** CRITICAL - This is the foundational architectural principle

**Applicability:** Universal - applies to all model elements

**Notes on Differences:**
- Model_PRINCIPLES.md uses "Concepts/Structures/Derivations" terminology
- AC___DC_Principles.md uses "Conceptual/Implementation" terminology (2-layer view)
- Principles.md mentions "Conceptual/Implementation" with asterisk noting "*Representational layer in ISO 11179"
- **Question:** How do the 2-layer and 3-layer views reconcile?

---

#### **A2: Concept Independence from Study Context**

**Source:** AC___DC_Principles.md (SP-1), Principles.md (Layers section)

**Statement:** Concepts SHALL be defined independent of specific studies, data standards, and implementation details.

**Requirements:**
- Concepts describe real-world entities abstractly
- Not context-dependent
- Human-readable
- Independent of SDTM, ADaM, or other standards

**Contrast with Implementation:**
- Implementation is context-dependent
- Machine-readable and executable
- Instantiated in specific data standards

**Rationale:**
- Reusability across studies
- Conceptual clarity
- Standards-agnostic reasoning

**Priority:** CRITICAL - Core to the conceptual/implementation separation

**Applicability:** Applies to all concept definitions

---

#### **A3: Implementation Linkage to Standards**

**Source:** AC___DC_Principles.md (SP-2), Principles.md (definitions)

**Statement:** Every implementation SHALL link to concrete data standards (SDTM, ADaM) and be machine-executable.

**Requirements:**
- Implementations are representations of concepts in data standards
- Must be machine-readable
- Must specify concrete mappings
- Must be executable by computational systems

**Rationale:**
- Automation capability
- Reduced transcription errors
- Validation automation
- Reuse of code

**Priority:** CRITICAL - Enables automation

**Applicability:** Applies to all implementation elements

---

#### **A4: Clear Separation Between Analysis and Derivation**

**Source:** AC___DC_Principles.md (SP-3), Principles.md (definitions)

**Statement:** The model SHALL distinguish between subject-level derivations and non-subject-level analyses.

**Definitions:**
- **Derivation:** Subject-level data handling to generate new subject-level data
- **Analysis:** Creation of non-subject-level aggregated data

**Rationale:**
- Different purposes require different approaches
- Subject-level vs aggregate operations
- Traceability requirements differ

**Priority:** HIGH - Important for scope clarity

**Applicability:** Applies to all methods and operations

---

#### **A5: Cube-Based Data Organization**

**Source:** AC___DC_Principles.md (SP-5), Model_PRINCIPLES.md (GP-1)

**Statement:** Data SHALL be organized as multi-dimensional cubes with dimensions, measures, and attributes.

**Structure:**
- **Dimensions:** Identify and organize observations (subject, treatment, visit)
- **Measures:** Quantitative or qualitative values being analyzed
- **Attributes:** Qualifying metadata

**Rationale:**
- Natural representation of clinical trial data
- Supports OLAP-style operations
- Aligns with ADaM BDS structure
- Enables flexible slicing and aggregation

**Priority:** HIGH - Core structural pattern

**Applicability:** Applies to all data structures

---

#### **A6: Slice-Based Subsetting**

**Source:** AC___DC_Principles.md (SP-7), Principles.md (definitions)

**Statement:** Data subsets SHALL be defined declaratively as slices by fixing dimension values or applying filters.

**Requirements:**
- Slices are immutable views
- Created by fixing one or more dimension values
- Can represent subsets of records, variables, or both
- May exist without methods (for analysis input)

**Rationale:**
- Declarative specification
- Reusability
- Clear provenance
- Separation of data selection from computation

**Priority:** HIGH - Fundamental operation

**Applicability:** Applies to all data subsetting

**Notes on Differences:**
- Principles.md asks: "do we use the term slice for a subset... Or is the term context better?"
- **Question:** Is "slice" the final terminology choice?

---

#### **A7: Method Input/Output/Argument Structure**

**Source:** AC___DC_Principles.md (SP-6), Principles.md (definitions)

**Statement:** All methods SHALL explicitly declare inputs, outputs, and arguments.

**Requirements:**
- Methods transform inputs to outputs
- Arguments parameterize behavior
- Inputs must be declared
- Outputs must be declared
- Arguments must be specified

**Rationale:**
- Explicit interface definition
- Type checking
- Dependency analysis
- Reproducibility

**Priority:** HIGH - Enables automated analysis

**Applicability:** Applies to all methods (derivation and analysis)

---

### Category B: Data & Analysis Integrity Principles

These principles ensure reproducibility, quality, and trustworthiness of analyses.

---

#### **B1: Analysis Reproducibility and Provenance**

**Source:** Model_PRINCIPLES.md (GP-2)

**Statement:** The AC/DC metamodel SHALL ensure reproducible analyses with clear metadata lineage through immutable entities and directed acyclic dependencies.

**Immutability Rules:**
1. Cubes are immutable - operations produce new cubes
2. Slices are immutable - views don't modify source
3. Methods produce new outputs - never modify inputs
4. No cube SHALL appear as both input and output of same method

**DAG Structure Rules:**
1. Source cubes are roots (no dependencies)
2. Derived cubes depend on upstream cubes
3. Result cubes are downstream of derived cubes
4. No cube may depend (directly or transitively) on itself

**Rationale:**
- Clear data lineage
- Reproducibility (same inputs → same outputs)
- Inspectable intermediate results
- Audit trail integrity
- Testability

**Priority:** CRITICAL - Core to scientific integrity

**Applicability:** Universal - applies to all derivations and analyses

---

#### **B2: Complete End-to-End Traceability**

**Source:** Model_PRINCIPLES.md (GP-3), AC___DC_Principles.md (implicitly in SP-1)

**Statement:** Every result SHALL be fully traceable backward through derivations, structure to source concepts.

**Traceability Chain:**
```
Display → Method → Slice → Cube → Measure → Concept
```

**Requirements:**
- All elements declare relationships
- Orphaned elements are validation errors
- Traceability extends to protocol objectives

**Rationale:**
- Regulatory compliance (21 CFR Part 11, ICH E9)
- Scientific reproducibility
- Audit capability
- Impact analysis
- Quality assurance

**Priority:** CRITICAL - Regulatory requirement

**Applicability:** Universal - applies to all elements

---

#### **B3: Explicit and Automated Quality Rules**

**Source:** Model_PRINCIPLES.md (GP-8)

**Statement:** Analysis checks, validation rules, and constraints SHALL be explicitly specified and automatically verified.

**Key Requirements:**
- Rules documented declaratively in model
- Rules automatically checked during validation
- Rules versioned with analysis model

**Examples:**
- Every analysis must reference at least one estimand
- Analysis populations defined before use
- Dependencies must be acyclic
- Estimands must include all ICH E9(R1) components
- P-values between 0 and 1
- Baseline values exist for change-from-baseline analyses

**Rationale:**
- Quality by design
- Automation reduces QC burden
- Transparency and auditability
- Consistency across analyses
- Traceability of violations

**Priority:** HIGH - Quality assurance

**Applicability:** Universal - applies to all model specifications

---

#### **B4: Precision in Specification**

**Source:** Principles.md (Rationale section)

**Statement:** Standardized structure SHALL enforce precision in specifying analysis and derivation settings and assumptions.

**Goal:** Reduced ambiguity through:
- Formal structure
- Explicit declarations
- Type constraints
- Validation rules

**Rationale:**
- Reduces misinterpretation
- Improves communication
- Enables automation
- Supports regulatory review

**Priority:** HIGH - Quality of specification

**Applicability:** Universal - applies to all specifications

---

#### **B5: Derivation Concept Atomicity**

**Source:** Principles.md (Derivation Concepts section)

**Statement:** Derivation concepts SHALL "do one thing and do it well" - complex derivations requiring sequences should be broken into multiple concepts.

**Requirements:**
- Single responsibility per derivation concept
- Sequences decomposed into atomic steps
- Each step traceable independently

**Derivation Concept Operations:**
- Update values for existing columns
- Produce new columns with values
- Produce new records
- Combinations of the above

**Rationale:**
- Clarity of purpose
- Reusability
- Testability
- Easier debugging

**Priority:** MEDIUM - Design quality

**Applicability:** Applies to derivation concept definitions

**Notes on Differences:**
- Principles.md asks: "What comes first: Method or Derivation Concept?"
- GSK approach: dataset = sequence of Methods creating Derivation Concepts
- Alternative: dataset = collection of Derivation Concepts defined by Methods
- **Question:** Which approach is preferred?

---

### Category C: Standards Compliance Principles

These principles ensure alignment with industry and regulatory standards.

---

#### **C1: CDISC Standards Alignment**

**Source:** Model_PRINCIPLES.md (GP-4), AC___DC_Principles.md (SP-2, SP-4)

**Statement:** The AC/DC metamodel SHALL align with CDISC standards (USDM, SDTM, ADaM, ARS) while providing higher-level abstraction.

**CDISC Standards Integration:**

1. **USDM (Unified Study Definitions Model)**
   - Protocol entities: study design, objectives, endpoints, estimands, populations
   - Links through concepts
   - Protocol specifications inform analysis planning
   - Example: USDM StudyEndpoint → AC/DC AnalysisConcept

2. **SDTM (Study Data Tabulation Model)**
   - Source data collection structure
   - Links through structure entities (source cubes) via concepts
   - Example: SDTM LB domain → AC/DC source cube

3. **ADaM (Analysis Data Model)**
   - Analysis-ready dataset structure
   - Links through structure entities via concepts
   - Example: AC/DC Cube → ADaM BDS dataset, AC/DC Measure → ADaM AVAL

4. **ARS (Analysis Results Standard)**
   - Analysis results metadata
   - Links through derivation entities
   - Example: AC/DC Method → ARS Analysis/AnalysisMethod
   - Example: AC/DC Display → ARS OutputDisplay/Output

**Requirements:**
- Source structures traceable to SDTM domains
- Analysis structures mappable to ADaM
- Concepts align with USDM protocol definitions
- Displays mappable to ARS OutputDisplay

**Rationale:**
- Industry interoperability
- Regulatory acceptance
- Ecosystem integration
- Standards-based tooling

**Priority:** CRITICAL - Industry requirement

**Applicability:** Universal - applies to all model elements

---

#### **C2: Regulatory Framework Compliance**

**Source:** Model_PRINCIPLES.md (GP-7), AC___DC_Principles.md (implicitly)

**Statement:** The metamodel SHALL support compliance with GxP, ICH guidelines, and regulatory requirements.

**ICH E9(R1) Estimand Framework:**
- Treatment variable
- Population
- Variable (endpoint)
- Population-level summary (intercurrent events + handling)
- Rationale/interpretation

**Additional Frameworks:**
- GxP Principles (Good Clinical, Laboratory, Manufacturing Practices)
- ICH E3 (Clinical Study Reports)
- ICH E9 (Statistical Principles)
- 21 CFR Part 11 (Electronic Records/Signatures)
- ALCOA+ Data Integrity principles

**Requirements:**
- Concepts support Estimand entities
- Analysis specifications reference estimands explicitly
- Validation verifies estimand completeness
- Display metadata traces to protocol objectives

**Rationale:**
- Health authority acceptance (FDA, EMA, PMDA)
- Scientific rigor
- Auditability
- Protection from regulatory risk

**Priority:** CRITICAL - Regulatory requirement

**Applicability:** Applies to confirmatory trial analyses

---

#### **C3: Scope Boundary Management**

**Source:** AC___DC_Principles.md (SP-8, SP-9)

**Statement:** The model SHALL explicitly define what is in scope vs out of scope.

**IN SCOPE:**
- Analysis and derivation concepts
- Subject-level derivations
- Analysis-level computations
- Statistical methods
- Data structures (cubes, dimensions, measures)
- Traceability to concepts
- Quality rules

**OUT OF SCOPE:**
- Raw data collection (SDTM covers this)
- Study design specification (USDM covers this)
- Implementation details (programming syntax)
- Infrastructure/platform specifics
- Execution scheduling
- User interface design

**Rationale:**
- Clear boundaries prevent scope creep
- Leverage existing standards where appropriate
- Focus on metamodel's unique value

**Priority:** HIGH - Prevents confusion

**Applicability:** Universal - defines model boundaries

---

#### **C4: Standards Interoperability**

**Source:** Principles.md (Rationale section), AC___DC_Principles.md (SP-2)

**Statement:** Standardized structure SHALL allow interchange of specifications between systems and organizations.

**Requirements:**
- Machine-readable format
- Standard vocabulary
- Common structure
- Version control

**Benefits:**
- Cross-organizational sharing
- Tool interoperability
- Reduced vendor lock-in
- Community knowledge sharing

**Rationale:**
- Industry efficiency
- Best practice dissemination
- Regulatory submissions

**Priority:** HIGH - Industry collaboration

**Applicability:** Applies to specification format and exchange

---

### Category D: Design Philosophy Principles

These principles reflect the guiding values and approaches for the model.

---

#### **D1: Declarative Analysis Specification**

**Source:** Model_PRINCIPLES.md (GP-6), AC___DC_Principles.md (SP-6, SP-7)

**Statement:** Analyses and derivations SHALL be specified declaratively ("what" not "how"), with implementations providing the "how."

**Key Characteristics:**
- Specify intent, not procedure
- Separate specification from implementation
- Enable multiple implementations of same specification
- Support validation independent of execution

**Benefits:**
- Platform independence
- Implementation flexibility
- Easier verification
- Clear intent

**Rationale:**
- Conceptual clarity
- Implementation alternatives
- Testing and validation
- Documentation quality

**Priority:** HIGH - Core design philosophy

**Applicability:** Applies to all specifications

---

#### **D2: Keep It Simple, Stupid (KISS)**

**Source:** Principles.md (KISS section)

**Statement:** Whenever possible, simplicity is a design goal, though some complexity is unavoidable.

**Approach:**
- Minimize unnecessary complexity
- Use clear, simple structures when possible
- Hide unavoidable complexity from end-users via tools
- Prefer straightforward solutions

**Rationale:**
- Easier adoption
- Reduced errors
- Better maintainability
- Lower training burden

**Priority:** FOUNDATIONAL - Guiding principle

**Applicability:** Universal - applies to all design decisions

---

#### **D3: Extensible Core with Progressive Refinement**

**Source:** Model_PRINCIPLES.md (GP-5)

**Statement:** The metamodel SHALL provide minimal core elements with extension mechanisms for specialized needs.

**Core Philosophy:**
- Minimal viable core
- Extension points for specialization
- Progressive disclosure of complexity
- Backward compatibility

**Example Extensions:**
- Study-specific concepts
- Organization-specific methods
- Therapeutic-area extensions
- Custom quality rules

**Rationale:**
- Broad applicability
- Specialization support
- Evolution without breaking changes
- Community contribution

**Priority:** MEDIUM - Enables growth

**Applicability:** Applies to model evolution

---

#### **D4: Common Language for Collaboration**

**Source:** Principles.md (Rationale section)

**Statement:** The model SHALL provide common language between statisticians, clinicians, data managers, programmers, and stakeholders.

**Stakeholder Benefits:**
- **Statisticians:** Clear analysis specification
- **Clinicians:** Understanding of endpoints
- **Data Managers:** Data structure clarity
- **Programmers:** Unambiguous requirements
- **Regulators:** Transparent documentation

**Rationale:**
- Reduced miscommunication
- Improved collaboration
- Better quality
- Faster development

**Priority:** HIGH - Team effectiveness

**Applicability:** Universal - affects all usage

---

### Category E: Operational Principles

These principles guide implementation, tooling, and usage.

---

#### **E1: LinkML as Modeling Language**

**Source:** Principles.md (Modeling Language section)

**Statement:** LinkML SHALL be used as the modeling language instead of UML.

**Rationale for LinkML:**
- Less complex than UML
- Free, open tooling
- Available for all operating systems
- Easier visualization
- No dependency on commercial software

**Comparison with USDM:**
- USDM uses UML
- UML requires Enterprise Architect (Windows-only, commercial)
- UML complex and inconsistent visualization

**Priority:** MEDIUM - Tool choice

**Applicability:** Applies to model representation

---

#### **E2: Machine Readability and Automation**

**Source:** Principles.md (Rationale section), AC___DC_Principles.md (SP-6)

**Statement:** Specifications SHALL be machine-readable to enable automated validation and code generation.

**Capabilities Enabled:**
- Direct link to programming code
- Automated validation
- Reduced transcription errors
- Code reuse
- Quality checks

**Rationale:**
- Error reduction
- Efficiency gains
- Consistency
- Faster development

**Priority:** HIGH - Automation benefit

**Applicability:** Applies to all specifications

---

#### **E3: Clear Linkage Through Model Layers**

**Source:** Principles.md (Rationale section), Model_PRINCIPLES.md (GP-3)

**Statement:** The model SHALL provide clear linkage from results to objectives/endpoints in USDM and vice versa.

**Traceability Path:**
```
USDM Objective → Endpoint → Estimand → 
Analysis Concept → Method → Display → Results
```

**Benefits:**
- Regulatory clarity
- Protocol alignment verification
- Change impact analysis
- Audit trail

**Priority:** HIGH - Regulatory necessity

**Applicability:** Universal - affects all elements

---

#### **E4: Tool-Hidden Complexity**

**Source:** Principles.md (KISS section)

**Statement:** Unavoidable complexity SHALL be hidden from end-users by tools.

**Approach:**
- User-friendly interfaces
- Reasonable defaults
- Progressive disclosure
- Expert mode for advanced users

**Rationale:**
- Accessibility
- Reduced learning curve
- Error prevention
- User satisfaction

**Priority:** MEDIUM - User experience

**Applicability:** Applies to tooling and interfaces

---

## Points of Difference Analysis

### 1. Layer Architecture Terminology

**Difference:**
- **Model_PRINCIPLES.md (GP-1):** Three layers: Concepts → Structures → Derivations
- **AC___DC_Principles.md (SP-1) & Principles.md:** Two layers: Conceptual → Implementation

**Analysis:**
- Three-layer model provides more granular separation
- Two-layer model may be higher-level abstraction
- Both emphasize unidirectional dependencies
- Structures might be considered part of Implementation in 2-layer view

**Impact:** CRITICAL - Needs reconciliation for consistent model definition

**Recommendation:** Clarify whether:
- Three-layer is the detailed view and two-layer is simplified
- Structures are conceptual or implementational
- Both views should coexist with explicit mapping

---

### 2. Slice vs Context Terminology

**Difference:**
- **AC___DC_Principles.md & Model_PRINCIPLES.md:** Use "slice" consistently
- **Principles.md:** Questions whether "context" is better term

**Quote from Principles.md:** *"Question: do we use the term slice for a subset (in terms of records and variables) of a dataset? Or is the term context better?"*

**Analysis:**
- "Slice" has OLAP/database precedent (data cube slicing)
- "Context" might suggest broader scoping concept
- "Slice" more specific to data subsetting operation

**Impact:** MEDIUM - Terminology clarity needed

**Recommendation:** Resolve terminology choice and ensure consistency

---

### 3. Method-First vs Concept-First Approach

**Difference:**
- **GSK approach (mentioned in Principles.md):** Dataset = sequence of Methods creating Derivation Concepts
- **Alternative approach:** Dataset = collection of Derivation Concepts defined by Methods

**Quote from Principles.md:** *"Question: What comes first: the Method or the Derivation Concept?"*

**Analysis:**
- Method-first: Procedural emphasis, execution order primary
- Concept-first: Declarative emphasis, what is created primary
- Both valid perspectives on same model

**Impact:** MEDIUM - Affects how specifications are written

**Recommendation:** 
- Clarify that both views are valid
- Concept-first aligns better with declarative principle (GP-6)
- Methods describe "how" to create concepts (the "what")

---

### 4. Analysis Concept Definition

**Difference:**
- **Not clearly defined** in any document

**Quote from Principles.md:** *"Question: what is the definition? Is it the entire sentence describing a single analysis?"*

**Analysis:**
- Critical term lacks clear definition
- Appears to be aggregated, non-subject-level computation
- Parallel to Derivation Concept but at analysis level

**Impact:** HIGH - Fundamental term needs clear definition

**Recommendation:** Define explicitly as:
- "A specification of a single analysis computation producing aggregated results from input data, including the analytical method, input slice, and output structure"

---

### 5. Reified Concept Terminology

**Difference:**
- **Principles.md** questions whether term is needed

**Quote:** *"Question: do we need terms like reified concept or will that confuse people?"*

**Analysis:**
- "Reified" = made concrete or real
- May refer to concepts instantiated as implementations
- Could be confusing jargon for non-technical users

**Impact:** LOW - Optional terminology

**Recommendation:** 
- Avoid "reified" in user-facing documentation
- Use clearer terms like "implemented concept" or "concrete instance"
- Reserve "reified" for technical/architectural discussions if needed

---

### 6. ISO 11179 Reference

**Difference:**
- **Principles.md** notes "*Representational layer in ISO 11179" 
- **Not mentioned** in other documents

**Analysis:**
- ISO 11179 is metadata registry standard
- Has Conceptual/Representational layer distinction
- Provides standards alignment precedent

**Impact:** LOW - Supporting reference

**Recommendation:** 
- Keep as supporting reference
- Not critical to core model definition
- Useful for standards alignment context

---

### 7. Scope Boundaries Explicit vs Implicit

**Difference:**
- **AC___DC_Principles.md (SP-8, SP-9):** Explicit IN SCOPE / OUT OF SCOPE sections
- **Other documents:** Implicit through what's discussed

**Analysis:**
- Explicit boundaries very helpful
- Prevents scope creep
- Clarifies interfaces with other standards

**Impact:** MEDIUM - Clarity benefit

**Recommendation:** 
- Adopt explicit IN SCOPE / OUT OF SCOPE in consolidated document
- Include in all principle documents

---

## Prioritization Analysis

### Priority Tiers

**CRITICAL (Must Have - Foundation):**
1. **A1: Layered Architecture** - Foundational structure
2. **B1: Reproducibility & Provenance** - Scientific integrity
3. **B2: Complete Traceability** - Regulatory requirement
4. **C1: CDISC Standards Alignment** - Industry interoperability
5. **C2: Regulatory Compliance** - Health authority acceptance
6. **A2: Concept Independence** - Reusability enabler

**HIGH (Should Have - Quality & Function):**
7. **A3: Implementation Linkage** - Automation enabler
8. **A4: Analysis/Derivation Separation** - Scope clarity
9. **A5: Cube-Based Organization** - Core data pattern
10. **A6: Slice-Based Subsetting** - Fundamental operation
11. **A7: Method Structure** - Interface definition
12. **B3: Explicit Quality Rules** - Quality assurance
13. **B4: Precision in Specification** - Ambiguity reduction
14. **C3: Scope Boundaries** - Prevents confusion
15. **C4: Standards Interoperability** - Cross-org sharing
16. **D1: Declarative Specification** - Design philosophy
17. **D4: Common Language** - Team effectiveness
18. **E2: Machine Readability** - Automation benefit
19. **E3: Clear Linkage** - End-to-end traceability

**MEDIUM (Could Have - Enhancement):**
20. **B5: Derivation Atomicity** - Design quality
21. **D3: Extensible Core** - Future-proofing
22. **E1: LinkML Choice** - Tool selection
23. **E4: Tool-Hidden Complexity** - User experience

**FOUNDATIONAL (Philosophy):**
24. **D2: KISS Principle** - Guiding philosophy for all decisions

### Prioritization Rationale

**CRITICAL priorities** are non-negotiable for model validity:
- Without layered architecture (A1), the model lacks structure
- Without reproducibility (B1) and traceability (B2), analyses are not trustworthy
- Without standards alignment (C1, C2), the model cannot be used in practice

**HIGH priorities** enable core functionality and quality:
- Enable automation (A3, A7, E2)
- Provide essential structure (A5, A6)
- Ensure quality (B3, B4)
- Enable collaboration (C4, D4, E3)

**MEDIUM priorities** improve usability and evolution:
- Enhance design quality (B5)
- Enable future growth (D3)
- Tool and UX choices (E1, E4)

**FOUNDATIONAL** (D2 - KISS) guides all other decisions but is not a discrete requirement.

---

## Applicability Analysis

### Universal Applicability (All Model Elements)

These principles apply to every element and usage:

- **A1: Layered Architecture** - All elements must fit in layer structure
- **A2: Concept Independence** - All concepts must be study-independent
- **B1: Reproducibility** - All operations must be reproducible
- **B2: Traceability** - All elements must be traceable
- **B4: Precision** - All specifications must be precise
- **C1: CDISC Alignment** - All elements align with CDISC
- **C3: Scope Boundaries** - All work respects boundaries
- **D2: KISS** - All designs should be as simple as possible
- **D4: Common Language** - All specifications support collaboration

### Context-Specific Applicability

**Confirmatory Trials Only:**
- **C2: Regulatory Compliance (ICH E9(R1))** - Estimand framework mandatory for confirmatory trials, less critical for exploratory

**Implementation Phase:**
- **A3: Implementation Linkage** - Only applies when creating executable specifications
- **E1: LinkML** - Tool choice for model representation
- **E2: Machine Readability** - Specification format choice
- **E4: Tool-Hidden Complexity** - UI/tool design

**Specific Operations:**
- **A4: Analysis/Derivation Separation** - When defining methods
- **A5: Cube Organization** - When defining data structures
- **A6: Slice Subsetting** - When selecting data
- **A7: Method Structure** - When defining methods
- **B5: Derivation Atomicity** - When defining derivation concepts

**Quality Assurance:**
- **B3: Explicit Quality Rules** - When creating validation specifications

**Evolution & Growth:**
- **D3: Extensible Core** - When adding new capabilities

**Interfaces:**
- **C4: Standards Interoperability** - When sharing specifications
- **E3: Clear Linkage** - When connecting to USDM or displaying results

### Applicability by Stakeholder

**Model Designers:**
- All principles apply
- Especially A1 (architecture), D2 (KISS), D3 (extensibility)

**Statisticians/Analysts:**
- B1, B2 (reproducibility/traceability)
- C2 (regulatory compliance)
- D1 (declarative specification)
- D4 (common language)

**Programmers/Implementers:**
- A3 (implementation linkage)
- A7 (method structure)
- B3 (quality rules)
- E2 (machine readability)

**Regulators/Auditors:**
- B2 (traceability)
- C1, C2 (standards & regulatory compliance)
- E3 (clear linkage)

**Data Managers:**
- A5 (cube organization)
- C1 (CDISC alignment)
- D4 (common language)

---

## Questions for Clarification

### Critical Questions (Must Resolve)

**Q1: Layer Architecture Reconciliation**
- **Question:** How do the 2-layer (Conceptual/Implementation) and 3-layer (Concepts/Structures/Derivations) views reconcile?
- **Context:** Different source documents use different terminology
- **Impact:** Fundamental to model definition
- **Suggested Resolution:** 
  - Define 3-layer as detailed architecture
  - Define 2-layer as higher-level abstraction where Structures + Derivations = Implementation
  - Or: Choose one as canonical and map other to it

**Q2: Analysis Concept Definition**
- **Question:** What exactly is an Analysis Concept? "Is it the entire sentence describing a single analysis?"
- **Context:** Fundamental term lacks clear definition (Principles.md)
- **Impact:** Cannot specify analyses without clear definition
- **Suggested Definition:** "A specification of a single analysis computation that produces aggregated (non-subject-level) results from input data, including the analytical method, input slice(s), and output structure."

**Q3: Method-First vs Concept-First**
- **Question:** What comes first: Method or Derivation Concept? (Principles.md)
- **Context:** GSK uses Method → Concept, alternative is Concept → Method
- **Impact:** Affects how specifications are structured
- **Suggested Resolution:** 
  - Concept-first aligns with declarative principle
  - Concepts define "what" to create
  - Methods define "how" to create concepts
  - Both views valid, but Concept-first is primary specification approach

### High Priority Questions (Should Resolve)

**Q4: Slice vs Context Terminology**
- **Question:** Should we use "slice" or "context" for data subsets? (Principles.md)
- **Context:** Terminology consistency needed
- **Impact:** User communication and documentation
- **Suggested Resolution:** Stick with "slice" (OLAP precedent, more specific)

**Q5: Reified Concept Terminology**
- **Question:** Do we need term "reified concept" or will it confuse people? (Principles.md)
- **Context:** Technical jargon vs clarity
- **Impact:** User comprehension
- **Suggested Resolution:** Avoid "reified" in user-facing docs, use "implemented concept"

**Q6: Analysis-Only Slices**
- **Question:** Should model allow slices with no method that are only used by Analysis Concepts? (Principles.md)
- **Context:** "To allow analyses to be performed on a slice of data that was not created by a Derivation Concept..."
- **Impact:** Flexibility vs consistency
- **Suggested Resolution:** Yes, allow - not all slices need derivations, some are just selection criteria for analysis inputs

### Medium Priority Questions (Nice to Resolve)

**Q7: Goals Section**
- **Question:** What are the specific goals for AC/DC model?
- **Context:** Principles.md has "Goals" section marked "Needs work!"
- **Impact:** Strategic clarity
- **Suggested Content:** 
  - Enable reproducible clinical trial analyses
  - Provide standard interchange format
  - Support regulatory compliance
  - Facilitate cross-organizational collaboration

**Q8: Extension Mechanisms**
- **Question:** What are the specific extension mechanisms for GP-5 (Extensible Core)?
- **Context:** Principle stated but mechanisms not detailed
- **Impact:** Model evolution capability
- **Suggested Exploration:** Define extension points, versioning, backward compatibility rules

**Q9: Quality Rule Catalog**
- **Question:** What is the complete catalog of quality rules for GP-8?
- **Context:** Examples given but not comprehensive list
- **Impact:** Implementation of validation engine
- **Suggested Action:** Develop comprehensive quality rule catalog

### Context & Background Questions

**Q10: Source Document Context**
- **Question:** What were the 5 CDISC ADaM examples analyzed?
- **Context:** Model_PRINCIPLES.md references Model_COMPARISON.md analysis
- **Scope:** Understanding evidence base
- **Relevance:** Validating principles against real-world examples

**Q11: eSAP Template Context**
- **Question:** What is the eSAP Template referenced?
- **Context:** Model_PRINCIPLES.md references eSAP_DOMAIN_DESIGN.md
- **Scope:** Understanding domain-driven design analysis
- **Relevance:** Domain design patterns and anti-patterns

**Q12: Intended Users**
- **Question:** Who are the primary intended users of AC/DC specifications?
- **Context:** Understanding audience for documentation and tooling
- **Scope:** Statisticians? Programmers? Both? Regulators?
- **Relevance:** Affects terminology choices, documentation level, tool design

**Q13: Implementation Timeline**
- **Question:** What is the timeline for AC/DC model implementation?
- **Context:** Understanding urgency of resolving open questions
- **Scope:** Planning for principle finalization and tooling development

**Q14: Relationship to Other Initiatives**
- **Question:** How does AC/DC relate to other CDISC initiatives (e.g., COSA, Dataset-XML, Define-XML)?
- **Context:** Understanding ecosystem positioning
- **Relevance:** Integration and compatibility planning

---

## Appendix: Source Mapping

### Principles by Source Document

#### AC___DC_Principles.md (Scope Principles)

- **SP-1:** Layered Architecture → **A1, A2**
- **SP-2:** Implementation Linkage → **A3, C1**
- **SP-3:** Analysis/Derivation Separation → **A4**
- **SP-4:** CDISC Alignment → **C1**
- **SP-5:** Cube Organization → **A5**
- **SP-6:** Method Structure & Declarative Approach → **A7, D1, E2**
- **SP-7:** Slice-Based Subsetting → **A6**
- **SP-8:** In Scope Boundaries → **C3**
- **SP-9:** Out of Scope Boundaries → **C3**

#### Model_PRINCIPLES.md (Guiding Principles)

- **GP-1:** Layered Architecture → **A1**
- **GP-2:** Reproducibility & Provenance → **B1**
- **GP-3:** Complete Traceability → **B2**
- **GP-4:** CDISC Standards Alignment → **C1**
- **GP-5:** Extensible Core → **D3**
- **GP-6:** Declarative Specification → **D1**
- **GP-7:** Regulatory Compliance → **C2**
- **GP-8:** Explicit Quality Rules → **B3**

#### Principles.md (Foundational)

- **Definitions Section:**
  - Analysis definition → **A4**
  - Derivation definition → **A4**
  - Concept definition → **A2**
  - Method definition → **A7**
  - Slice definition → **A6**
  - Implementation definition → **A3**

- **Rationale Section:**
  - Interchange → **C4**
  - Automation/reuse → **E2**
  - Reduced ambiguity → **B4**
  - Traceability → **E3**
  - Common language → **D4**

- **KISS Section:** → **D2, E4**
- **Modeling Language Section:** → **E1**
- **Layers Section:** → **A2** (conceptual/implementation)
- **Derivation Concepts Section:** → **B5**

### Cross-Reference Matrix

| Principle | AC___DC | Model_PRIN | Principles |
|-----------|---------|------------|------------|
| A1: Layered Arch | SP-1 | GP-1 | Layers |
| A2: Concept Indep | SP-1 | - | Definitions, Layers |
| A3: Implementation | SP-2 | - | Definitions, Rationale |
| A4: Analysis/Deriv | SP-3 | - | Definitions |
| A5: Cube Org | SP-5 | - | - |
| A6: Slice Subset | SP-7 | - | Definitions |
| A7: Method Struct | SP-6 | - | Definitions |
| B1: Reproducibility | - | GP-2 | - |
| B2: Traceability | - | GP-3 | Rationale |
| B3: Quality Rules | - | GP-8 | - |
| B4: Precision | - | - | Rationale |
| B5: Atomicity | - | - | Deriv Concepts |
| C1: CDISC Align | SP-2, SP-4 | GP-4 | - |
| C2: Regulatory | - | GP-7 | - |
| C3: Scope Bound | SP-8, SP-9 | - | - |
| C4: Interop | - | - | Rationale |
| D1: Declarative | SP-6 | GP-6 | - |
| D2: KISS | - | - | KISS |
| D3: Extensible | - | GP-5 | - |
| D4: Common Lang | - | - | Rationale |
| E1: LinkML | - | - | Modeling Lang |
| E2: Machine Read | SP-6 | - | Rationale |
| E3: Clear Link | - | - | Rationale |
| E4: Tool-Hidden | - | - | KISS |

---

## Summary & Next Steps

### Summary

This consolidation identifies **24 unique principles** across 5 categories:
- **7 Architectural** principles define structure
- **5 Data & Analysis Integrity** principles ensure quality
- **4 Standards Compliance** principles ensure regulatory acceptance
- **4 Design Philosophy** principles guide approach
- **4 Operational** principles guide implementation

**Key Strengths:**
- Strong foundation in CDISC standards
- Clear emphasis on reproducibility and traceability
- Regulatory compliance built-in
- Declarative specification approach

**Key Gaps Identified:**
- Layer architecture terminology needs reconciliation (2 vs 3 layers)
- Analysis Concept lacks clear definition
- Several open questions in Principles.md need resolution
- Some principles implicit rather than explicit

### Recommended Next Steps

**Immediate (Critical):**
1. **Resolve layer architecture** - 2-layer vs 3-layer terminology
2. **Define Analysis Concept** explicitly
3. **Resolve Method vs Concept ordering** question
4. **Finalize "slice" terminology** choice

**Near-Term (High Priority):**
5. **Complete Goals section** in foundational principles
6. **Develop quality rule catalog** for GP-8
7. **Define extension mechanisms** for GP-5
8. **Create comprehensive glossary** merging all definitions

**Medium-Term:**
9. **Develop compliance checklist** mapping principles to validation rules
10. **Create principle implementation guide** for tool developers
11. **Establish principle versioning** and change management process
12. **Develop training materials** explaining principles to different stakeholders

---

**END OF CONSOLIDATED PRINCIPLES DOCUMENT**

**Document Status:** DRAFT - Requires review and resolution of open questions

**Next Review:** TBD

**Reviewers Needed:**
- Model Architects
- Statisticians
- CDISC Standards Experts
- Regulatory Affairs
- Implementation Teams