> [!CAUTION]
> This is a work in progress!

# AC/DC Model

## Principles

### Principle Classification Framework

Principles are classified into 5 categories based on their primary concern:

| Category | Focus | Priority Level |
|----------|-------|----------------|
| **A: Architectural** | Structure, layers, dependencies | CRITICAL |
| **B: Data & Analysis Integrity** | Reproducibility, traceability, quality | CRITICAL |
| **C: Standards Compliance** | CDISC, regulatory, ICH | CRITICAL |
| **D: Design Philosophy** | Guiding values and approaches | FOUNDATIONAL |
| **E: Operational** | Tools, implementation, usage | SUPPORTING |

---

### Category A: Architectural Principles

These principles define the fundamental structure and organization of the AC/DC model.

---

#### **A1: Layered Architecture with Unidirectional Dependencies**

**Statement:** The AC/DC model SHALL maintain strict separation between layers with unidirectional dependency flow.

**Three-Layer Structure:**
- **Concepts (Bottom Layer):** Abstract definitions of biomedical, derivation, and analysis concepts
- **Structures (Middle Layer):** Concrete data organization (dimensions, measures, attributes, cubes)
- **Implementation (Top Layer):** Transformations and presentations (slices, methods, displays)

**Dependency Flow:**
```
Implementations → Structures → Concepts
           (depend_on)  (depend_on)
```

**Rules:**
1. Concepts SHALL NOT reference structures or implementations
2. Structures SHALL ONLY reference concepts, NOT implementations
3. Implementations MAY reference both structures and concepts
4. Elements must belong to exactly one layer

**Rationale:**
- Clear separation of concerns
- Independent verification of each layer
- Reusability across analyses
- No circular dependencies
- Maintainability

**Priority:** CRITICAL - This is the foundational architectural principle

**Applicability:** Universal - applies to all model elements

---

#### **A2: Concept Independence from Study Context**

**Statement:** Concepts SHALL be defined independent of specific studies, data standards, and implementation details.

**Requirements:**
- Concepts describe real-world entities abstractly
- Not context-dependent
- Human-readable
- Independent of SDTM, ADaM, or other standards

**Contrast with Structures and Implementation:**
- Structures and Implementation are context-dependent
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

**Statement:** Every implementation SHALL link to concrete data standards (SDTM, ADaM) through structures and be machine-executable.

**Requirements:**
- Implementations are representations of concepts in code
- Must be machine-readable
- Require concrete mappings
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

---

#### **A7: Method Input/Output/Argument Structure**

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

**Statement:** The AC/DC model SHALL ensure reproducible analyses with clear metadata lineage through immutable entities and directed acyclic dependencies.

**Immutability Rules:**
1. Cubes are immutable - operations produce new cubes
2. Slices are immutable - views don't modify source
3. Methods produce new outputs - never modify inputs
4. No cube SHALL appear as both input and output of same method

> [!IMPORTANT]
> **Question** Is this true for cubes? Can a method not take a cube as input and then add records or variables to that cube?

**DAG * Structure Rules:**
1. Source cubes are roots (no dependencies)
2. Derived cubes depend on upstream cubes
3. Result cubes are downstream of derived cubes
4. No cube may depend (directly or transitively) on itself

\* Directed Acyclic Graph - graph structure with no cycles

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

**Statement:** Every result SHALL be fully traceable backward through implementation, structure to source concepts.

**Traceability Chain:**
```
Display → Analysis Results → Method → Measure → Slice → Cube → Concept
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

---

### Category C: Standards Compliance Principles

These principles ensure alignment with industry and regulatory standards.

---

#### **C1: CDISC Standards Alignment**

**Statement:** The AC/DC model SHALL align with CDISC standards (USDM, SDTM, ADaM, ARS) while providing higher-level abstraction.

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

**Statement:** The model SHALL support compliance with GxP, ICH guidelines, and regulatory requirements.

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
- Focus on model's unique value

**Priority:** HIGH - Prevents confusion

**Applicability:** Universal - defines model boundaries

---

#### **C4: Standards Interoperability**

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

**Statement:** The model SHALL provide minimal core elements with extension mechanisms for specialized needs.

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


> [!CAUTION]
> Anything below this message is not yet reviewed.

## Open Questions

### 1. Analysis Concept Definition

> [!IMPORTANT]
> **Question** Can we define Analysis Concept as "A specification of a single analysis computation producing aggregated results from input data"?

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

