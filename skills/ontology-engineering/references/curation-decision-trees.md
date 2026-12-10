# Ontology Curation Decision Trees: Verifying Logic with Evidence

A coherent ontology is a necessary start, but it is not a guarantee of correctness. A reasoner that doesn't produce unsatisfiable classes simply proves that the ontology is logically consistent; it cannot tell you if a definition captures the domain's intent, if a disjointness axiom is too aggressive, or if two classes are accidentally identical. To move from "it reasons" to "it is correct," use specific checks that generate verifiable claims.

## Standards for Evidence

To ensure a "verified" claim is meaningful, every reported check should include the following evidence:
1. **The Graph:** Specify whether the check ran on the asserted ontology or the inferred closure (after `robot reason`), and name the file used.
2. **The Command:** Provide the exact command line executed.
3. **The Result:** Include the final line of output and the exit code.
4. **The Negative Control:** Demonstrate a deliberately broken version of the ontology that the check correctly rejects. A test that cannot fail provides no proof of success. Read the failure message as well as the exit code: ROBOT also exits 1 when the command itself is wrong.

## Curation Workflow

Depending on your current task, different checks are appropriate:
- **When adding a defined class (`EquivalentTo`):** Start with an Equivalence guard, then check the Inferred-closure diff, and finally use Justifications to explain any new inferences.
- **When modifying `DisjointClasses` axioms:** Compare the asserted axioms (`robot diff`), use the Inferred-closure diff, and then check for Disjointness side effects.
- **When finishing a module or merging:** Perform an Integration build to find missing disjointness, followed by a check for side effects.
- **When reviewing CNL rendering:** Use Golden-sentence tests.
- **When explaining a reasoner's conclusion:** Use Justifications.

## The Check Recipes

### 1. The Equivalence Guard
When the reasoner infers that two classes are equivalent—even though they weren't asserted as such—it often points to a duplicate definition or a sufficient condition that is too broad.

```bash
robot reason --reasoner hermit --input module.owl \
  --equivalent-classes-allowed asserted-only
```

Leave `--output` out when you only need the verdict. Do not use `--output /dev/null`: ROBOT cannot infer a format from it and exits 1, which looks like a failed check.

If this command exits with code 1, it will name the inferred pairs (e.g., `SupportVisit == AideVisit`). In these cases, merge the duplicates or tighten the definitions.

### 2. Inferred-Closure Diffs (Impact Analysis)
Before admitting a change, see exactly what that change entails. By comparing the inferred class hierarchies of the ontology before and after the change, you can isolate the logical impact.

```bash
for f in before after; do
  robot reason --reasoner hermit --input $f.owl \
    --axiom-generators "SubClass EquivalentClass" \
    --exclude-tautologies structural \
    --create-new-ontology true --output $f-closure.owl
  robot query --input $f-closure.owl --query ancestors.rq $f-ancestors.tsv
  sort -o $f-ancestors.tsv $f-ancestors.tsv
done
robot diff --left before-closure.owl --right after-closure.owl \
  --format markdown --output closure-diff.md
diff before-ancestors.tsv after-ancestors.tsv > ancestors-diff.txt
```

`ancestors.rq` lists every named superclass, direct or indirect:

```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?class ?ancestor WHERE {
  ?class rdfs:subClassOf+ ?ancestor .
  FILTER (isIRI(?class) && isIRI(?ancestor) && ?ancestor != owl:Thing)
}
```

The reasoned output holds **direct** inferred superclasses only. `--include-indirect true` did not change that in ROBOT 1.9.8, so the recipe does not rely on it. Read the two diffs differently:

- **`closure-diff.md`** compares direct parents. It detects every change, because two hierarchies with the same direct links have the same full closure. But a "Removed" line is not a lost entailment.
- **`ancestors-diff.txt`** compares the full closure. A line there is a real gained (`>`) or lost (`<`) subsumption. Explain each one with Recipe 3, and report lost subsumptions first.

Review every line of `ancestors-diff.txt`, and every added or removed equivalence in `closure-diff.md`. A change that is truly "wording only" must give an empty diff of both the closures and the asserted logical axioms.

Compare disjointness on the asserted ontologies, and report it as asserted:

```bash
robot diff --left before.owl --right after.owl --format markdown --output asserted-diff.md
```

Add `DisjointClasses` to `--axiom-generators` only if you need *inferred* disjointness, and only on a small module. It can be slower by orders of magnitude: on one module that imports BFO 2020, the run took under a minute without it and was stopped unfinished after more than 15 minutes with it. Such a diff also contains trivial `Nothing DisjointWith X` lines.

### 3. Justifications
A justification is the minimal set of axioms required to entail a specific conclusion. ROBOT can explain any entailment, including those beyond unsatisfiability.

```bash
# Explain why A is a subclass of B
robot explain --input module.owl --reasoner hermit \
  --prefix "t: http://example.org/t#" \
  -M entailment --axiom "t:A SubClassOf t:B" --explanation why.md

# Explain why the ontology is inconsistent
robot explain --input module.owl --reasoner hermit -M inconsistency --explanation why.md
```

*Note: When using `--axiom`, always use a CURIE with the `--prefix` flag; providing a full `<IRI>` often leads to Manchester parse errors.*

### 4. Integration Builds and Missing Disjointness
Conflicts between modules often only surface when they are built together. To find these, merge your modules with a shared disjointness module and search for sibling classes that lack a disjointness axiom or a note saying that they may overlap.

Use a custom `robot report` rule with the following SPARQL query (`missing-disjointness.rq`):

```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT DISTINCT ?entity ?property ?value WHERE {
  ?entity rdfs:subClassOf ?parent .
  ?value rdfs:subClassOf ?parent .
  ?entity a owl:Class . ?value a owl:Class .
  FILTER (isIRI(?entity) && isIRI(?value) && isIRI(?parent) && STR(?entity) < STR(?value))
  FILTER NOT EXISTS { ?entity owl:disjointWith ?value }
  FILTER NOT EXISTS { ?value owl:disjointWith ?entity }
  FILTER NOT EXISTS {
    ?ax a owl:AllDisjointClasses ; owl:members ?list .
    ?list rdf:rest*/rdf:first ?entity . ?list rdf:rest*/rdf:first ?value .
  }
  FILTER NOT EXISTS {
    ?entity skos:note ?n .
    FILTER (CONTAINS(STR(?n), CONCAT("May overlap with <", STR(?value), ">")))
  }
  FILTER NOT EXISTS {
    ?value skos:note ?m .
    FILTER (CONTAINS(STR(?m), CONCAT("May overlap with <", STR(?entity), ">")))
  }
  BIND (rdfs:subClassOf AS ?property)
}
```

Register this in your profile TSV as `WARN<TAB>file:/absolute/path/missing-disjointness.rq`, then run:

```bash
robot merge --input a.owl --input b.owl --input disjointness.owl --output integrated.owl
robot report --input integrated.owl --profile profile.tsv --fail-on ERROR --output report.tsv
```

Any reported sibling pair must either be made disjoint or recorded as overlapping, with a `skos:note` on either class in this exact form, using the other class's full IRI:

```
May overlap with <http://example.org/t#B>: one person can be both.
```

The query suppresses only the pair that such a note names. Other notes, such as open questions or provenance, suppress nothing.

### 5. Detecting Disjointness Side Effects
A disjointness axiom can unintentionally make a defined class unsatisfiable if the domain allows an entity to hold both roles. The reasoner can automatically detect these conflicts.

```bash
robot reason --reasoner hermit --input integrated.owl \
  --dump-unsatisfiable unsat.ofn
robot explain --input integrated.owl --reasoner hermit \
  -M unsatisfiability --unsatisfiable all --explanation unsat.md
```

Use `--unsatisfiable root` to focus on the primary causes. In the resulting `unsat.md`, look for justifications containing a `DisjointWith` axiom.

To resolve these, verbalize the classes in the justification using `verbalize-ontology-class` (from the `semantic-web-agent`) and present the CNL sentences to the domain owner. The owner can then decide whether to narrow the disjointness, tighten the definition, or accept the empty class with a note.

### 6. Golden-Sentence Tests for CNL
To ensure consistent rendering, maintain a set of "golden sentences" for each axiom shape used in the ontology (such as `some`, `only`, inverse properties, and disjointness). 

Whenever the renderer or configuration changes, re-render these axioms and compare the output against the expected sentences. Because the deterministic CNL is the authoritative reading of an axiom, it should always be preferred over LLM paraphrases. 

*Note: Rendering of negation (`not`) and `only` without a matching `some` is currently under verification; prioritize checking these shapes first.*
