# Reasoning Fundamentals

This guide provides the logical foundations for interacting with OWL 2 ontologies and interpreting reasoning results.

A TBox holds intensional constraints (GCIs, role/domain/range restrictions); an ABox holds extensional assertions. Classification computes the TBox subsumption hierarchy. In EL++, subsumption is inter-reducible with satisfiability, ABox consistency, and instance checking.

## 1. The Logic: OWL 2 EL Inference Rules

When using a reasoner (e.g., ELK), the engine applies these rules to derive new knowledge. Understanding these rules is essential for interpreting entailment explanations.

| Rule | Pattern | Meaning |
|---|---|---|
| **Subsumption** | A ⊑ B, B ⊑ C ⇒ A ⊑ C | Class hierarchy is transitive |
| **Conjunction** | A ⊑ B, A ⊑ C ⇒ A ⊑ B ⊓ C | A is a subclass of both B and C |
| **Existential** | A ⊑ ∃r.C, C ⊑ D ⇒ A ⊑ ∃r.D | Restriction propagates up the hierarchy |
| **Equivalence** | A ≡ B ⇒ A ⊑ B and B ⊑ A | Defined classes are symmetric |
| **Conjunction Inference** | A ⊑ B ⊓ C ⇒ A ⊑ B and A ⊑ C | A inherits from each conjunct |
| **Role Inclusion** | r ⊑ s, A ⊑ ∃r.C ⇒ A ⊑ ∃s.C | Transitive/hierarchical roles stay tractable |
| **Bottom/Nominal** | A ⊑ ⊥ ⇒ A unsatisfiable | `owl:Nothing` and single `objectOneOf` allowed; `ObjectAllValuesFrom` excluded |

*Note: A, B, C, D are classes; r, s are object properties. ⊑ = `rdfs:subClassOf`, ≡ = `owl:equivalentClass`, ∃r.A = `owl:someValuesFrom`.*

Stay tractable: reflexive roles and range restrictions need a syntactic restriction. Symmetric/inverse roles make subsumption ExpTime-complete; unrestricted range with role inclusions is PSpace-hard to undecidable.

**These rules cover OWL 2 EL only.** BFO 2020 and most ontologies aligned to it use constructs outside EL, such as inverse properties, universal restrictions and disjunction. A clean ELK run on such an ontology proves nothing about the constructs ELK ignores. Use HermiT (with JFact as a cross-check) unless `robot validate-profile --profile EL` accepts the module. Two traps outside EL:
- **Vacuous universals.** `A SubClassOf r only B` holds for an A with no r at all. Pair it with `r some B` when at least one is intended.
- **Equivalent properties merge their constraints.** `EquivalentObjectProperties(r, s)` gives r every domain and range of s, and s every domain and range of r.

---

## 2. Interpreting Reasoning Results

A reasoning trace maps logical steps to the inference rules defined above.

### Example Proof: Deriving D ⊑ E

**Given Axioms:**
[1] A ≡ ∃r.B
[2] C ⊑ B ⊓ H ⊓ I
[3] D ≡ ∃r.C ⊓ G
[4] E ≡ A ⊓ F
[5] D ⊑ F ⊓ J
[6] D ⊑ K

**Proof Trace:**

| Step | Premises | Conclusion | Justification |
|---|---|---|---|
| **1** | [1], [2], [3] | D ⊑ A | D ⊑ ∃r.C ∧ C ⊑ B ⇒ D ⊑ ∃r.B; ∃r.B ⊑ A ⇒ D ⊑ A |
| **2** | STEP1, [4], [5] | D ⊑ E | D ⊑ A ∧ D ⊑ F ⇒ D ⊑ A ⊓ F; A ⊓ F ⊑ E ⇒ D ⊑ E |

---

## 3. Structured Derivation Prompt (DSL Format)

When generating a logical derivation from a set of axioms, use the following structured prompt to produce a clear, step-by-step explanation. This format is designed for integration into agent toolchains that require machine-parseable proof output while remaining human-readable.

```
You are an expert in logical reasoning. Your task is to
produce a clear and easily understandable explanation that
demonstrates how the conclusion logically follows from the
given axioms.

(Inference rules here if applied)

## Output Format Requirements
Your response MUST follow this exact format:

AXIOMS_USED: {list of axiom identifiers}

SIMPLIFY:
[axiom_id]: [original_axiom] → [simplified_form]

...

DERIVE:
STEP[n]: [premise_list] ⊢ [conclusion]
EXPLANATION: [a simple explanation of the derivation]
...

(An example here if applied)

## Task
Given the following axioms:
(0) Axiom 0
(1) Axiom 1. . .

**Target Conclusion**: {conclusion}

**Instructions:**
(1) Identify and list only the axioms that are essential for deriving the conclusion.
(2) Simplify each selected axiom by extracting only the logically relevant components.
(3) Present your response using the required DSL format, with clearly defined AXIOMS_USED, SIMPLIFY, and DERIVE sections.
(4) In the DERIVE section, break the reasoning into meaningful steps. Each STEP should capture a key intermediate result that contributes to the overall derivation, while maintaining logical clarity and completeness.
```
(Source: Yang, Hui, Jiaoyan Chen, and Uli Sattler. "Large Language Model for OWL Proofs." arXiv preprint arXiv:2601.12444 (2026).)

Treat a derivation produced with this prompt as an *explanation*, not a justification. Check that its AXIOMS_USED match a justification computed by a reasoner (`robot explain`, below) before relying on it.

---

## 4. Counter-Concepts and Justifications

### Subsumption is unsatisfiability of a counter-concept
O ⊨ C ⊑ D if and only if C ⊓ ¬D is unsatisfiable in O. Every axiom shape therefore has a *counter-concept*: a class expression that must be empty if the axiom holds. A real case of the counter-concept refutes the axiom.

| Axiom | Counter-concept | Is a counterexample informative? |
| :--- | :--- | :--- |
| `DisjointClasses(C, D)` | C ⊓ D | Yes: one thing that is both a C and a D |
| `A EquivalentTo B and (R some E)` (sufficient half) | B ⊓ ∃R.E ⊓ ¬A | Yes: a case the definition captures but should not |
| `A SubClassOf B` | A ⊓ ¬B | Yes |
| `A SubClassOf R some C` | A ⊓ ∀R.¬C | Rarely. Under the open-world assumption, an A with no recorded R already satisfies it, so counterexamples are vacuous |

To test a counter-concept, declare it as a class (for example with `robot template`, an `EC %` column holding `'label a' and 'label b'`) and reason. If the class is unsatisfiable, the axiom is already entailed.

### Justifications explain any entailment
A justification is a minimal set of axioms that entails a conclusion. It applies to every entailment (a subsumption, an equivalence, an inconsistency), not only to unsatisfiable classes:

```bash
robot explain --input o.owl --reasoner hermit --prefix "t: http://example.org/t#" \
  -M entailment --axiom "t:A SubClassOf t:B" --explanation why.md
robot explain --input o.owl --reasoner hermit -M unsatisfiability --unsatisfiable all --explanation unsat.md
robot explain --input o.owl --reasoner hermit -M inconsistency --explanation why.md
```

In `--axiom`, write CURIEs with `--prefix`; a full `<IRI>` fails to parse. The output is Manchester syntax with labels, which you can show beside the CNL for each named class. [Curation decision trees](curation-decision-trees.md) uses these for disjointness side effects and for what-if checks.
