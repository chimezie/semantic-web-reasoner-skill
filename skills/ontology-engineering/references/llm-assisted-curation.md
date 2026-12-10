# LLM-Assisted Curation: Roles, Vetoes, and Evidence

This guide outlines the workflow for curating an ontology when multiple agents are involved—such as an implementer, a tester, and a domain-advice model—or when an LLM is used to evaluate axioms. This approach is based on research indicating that LLM verdicts on axioms can be unreliable, and that incorrect LLM advice can significantly degrade the accuracy of human experts.

To mitigate these risks, we follow a simple principle: an LLM may raise objections, but only a human owner can accept an axiom.

## Collaborative Roles

The curation process is divided into four distinct roles to ensure a system of checks and balances:

- **The Implementer** writes the axioms, definitions, and annotations, and performs the technical checks described in the [Curation Decision Trees](curation-decision-trees.md). To maintain objectivity, the implementer never accepts their own work.
- **The Tester** independently re-derives every result from the source files before reviewing the implementer's report. To prevent self-preference bias, the tester uses a different model family than the implementer.
- **The Domain Model** (e.g., `medical-concept`) provides specialized advice on the nature of the domain. However, this advice is treated as guidance and does not count as formal evidence for an axiom.
- **The Owner** is the final authority. They decide the meaning of the domain and are the only ones permitted to accept or reject an axiom.

## The Hierarchy of Evidence

When different sources provide conflicting information, we resolve the conflict using the following order of priority:
1. The axioms and textual definitions of the source ontologies being reused (e.g., CPR, IAO, BFO, RO).
2. The published papers and documentation of the source authors.
3. The decisions of the Owner.
4. Advice from a domain model.

Advice from a domain model is highly valuable when the primary sources are silent, but it never overrides them.

## The Veto Philosophy

To avoid over-reliance on unreliable LLM approvals, we apply a strict "veto only" rule:

- **LLMs object; they do not approve.** A statement that "no objection was found" is not an approval; it simply means the candidate is ready for the owner's review.
- **Prioritize counterexamples over verdicts.** Instead of asking "Is A a subclass of B?", ask "Can there be an instance of A that is not a B? If so, describe it."
- **Iterative Refinement.** Any repair proposed to address an objection is treated as a new candidate and must undergo the same review loop.
- **Owner-First Review.** The owner first reviews the candidate via its verbalized CNL sentence. An LLM's objection is presented only if it includes a concrete counterexample. Arguments *in favor* of an axiom are only shown if the owner explicitly requests them.

## Handling Conflicts and Findings

If an LLM's responses contradict each other or the current module, the conflict is reported to the owner exactly as found. We never "quietly" resolve contradictions to create a false sense of consistency.

Every review result is recorded in a structured table (`id, severity, artifact, location, claim, evidence, witness, closure_diff, proposed_change`) using the following severity levels:

- **Error:** A mistake supported by concrete evidence, such as a reasoner result, a justification, a cited source line, or an owner's verdict.
- **Gap:** A missing element essential to the domain, such as a required class or defining condition.
- **Question:** A point of uncertainty, or an objection that lacks a concrete counterexample or source citation.
- **Consequence:** An inference triggered by a change, as identified by a closure diff. These may be intended.
- **Wording:** Changes limited to labels or definition text. A "wording only" change should be supported by an empty closure diff.

A finding without a witness (a concrete counterexample) or a cited source line is categorized as a `question`, not an `error`.

## Managing Long-Term Curation

For extended curation efforts, maintain a session-state file and number the work in parts so that new sessions can resume seamlessly. Every report must list the exact commands run, including their final output line and exit code; any result that is merely described without being shown is considered "not run."
