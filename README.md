# gUFO-East Asian Width

A gUFO specification ontology of Unicode Standard Annex #11, East Asian Width. Namespace `https://hiltonroscoe.com/ns/gufo/uax11#`. Turtle prefix `uax11`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The pinned annex under `references/` remains under its publisher's terms.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

UAX #11 revision 46, dated 2026-07-31, Unicode 18.0.0. The pinned copy is `references/tr11-46.html`. The undated latest URL is not the pin. The previous revision, tr11-44, is not the pin. No corrigendum of revision 46 is pinned.

The domain module is the six default property values, the two resolved widths, and the twelve recommendations. Definitions in the Turtle are original wording. `uax11:specQuote` is declared and unused.

## Event-B

Revision 46 has no behavioral feature with one after-state. This repository has no Camille text, no Event-B coverage registry, and no Rodin save.

The reading is the pinned file `references/tr11-46.html`, not only the Turtle. Section 5 states guidelines and says they may be overridden, so a machine that always applied one mapping would assert a necessity the annex does not. Section 4.3 makes a wide variation request ignorable when the font has no wide form, so the resolved width is not one value. Those sentences stay in the OWL module or in the coverage rationale. They are not a second after-state.

No proofs remain, because there is no machine.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the gUFO use rules, the competency catalog, the reference procedure, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/width-cq.ttl` are the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr11-46.html          pinned revision 46
ontology/foundational.ttl        spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl   the annex, Unicode 18.0.0, the character database, and UTS #51
ontology/width.ttl               the six values, the resolutions, and the recommendations
ontology/width-abox.ttl          the closed individuals
ontology/references.ttl          T2 citation of UAX #41. Not loaded by the gate
ontology/clauses.ttl             leaf manifest
ontology/coverage.ttl            one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of the pinned edition
ontology/provisions.tsv          requirement rows. Revision 46 has none
cq/                              competency questions the gate executes
docs/clause-map.md               clause to phase map
```

The spine imports only gUFO and markup. UAX #41 is a citation of a different edition, not an import. The character table is not copied.
