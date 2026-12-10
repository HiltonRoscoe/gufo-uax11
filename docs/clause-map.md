# Clause-to-phase map

UAX #11, East Asian Width, revision 46, dated 2026-07-31, Unicode 18.0.0. Editor: Ken Lunde.

Pinned edition: `references/tr11-46.html` (`https://www.unicode.org/reports/tr11/tr11-46.html`). The undated latest URL is not the pin. The previous revision, tr11-44, is not the pin. No corrigendum of revision 46 is pinned.

The annex defines the East_Asian_Width property. It does not define a formal language, and it says its guidelines may be overridden, so the annex individual is not a `markup:HostSpecification`.

## How this ontology refers to others

Decide one row before the first axiom of a construct. The spine comment repeats these rows.

| Document | Cited edition | Ontology and modeled edition | Row |
|---|---|---|---|
| gUFO | | `http://purl.org/nemo/gufo#` | Import |
| markup | | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. Queue edge. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| This annex | Revision 46, 2026-07-31, Unicode 18.0.0 | This ontology | The pin. `uax11:annex11` is `markup:NormativePublication` |
| The Unicode Standard | Version 18.0.0, the version of which this annex is a part | None. `https://hiltonroscoe.com/ns/gufo/unicode#` has no ontology | T4. `uax11:unicodeStandard1800` is `markup:ReferencedPublication`. Not an import |
| Unicode Character Database | The database for Unicode 18.0.0, including EastAsianWidth.txt and StandardizedVariants.txt | None | T4. `uax11:unicodeCharacterDatabase` is `markup:ReferencedPublication`. The table is not copied. Not an import |
| UTS #51 | Named by revision 46, without a date | None | T4. `uax11:uts51` is `markup:ReferencedPublication`. No emoji class is declared here. Not an import |
| UAX #41 | The common references annex named by revision 46, undated | gufo-uax41 models revision 38, 2026-10-01, Unicode 18.0.0 | T2. `ontology/references.ttl`. The spine does not import `https://hiltonroscoe.com/ns/gufo/uax41#`. A width value is not a bibliographic key |
| ISO/IEC 8859-1 and KS X 1003 | Named in a note that explains the won sign | None | Not incorporated. Not an import |

T1 matches nothing. Grove, XDM, functions, and serialization are not this annex. No `markup:alignsWith`. The spine imports only gUFO and markup. `ontology/references.ttl` is not loaded by the gate, so the reasoner does not import `https://hiltonroscoe.com/ns/gufo/citation#`.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. No domain class |
| P2 | `ontology/width.ttl` | The numbered sections below |

The title, summary, status, contents, references, acknowledgments, and modifications are front matter. They are not leaves.

## Leaves

| Clause id | Heading | Status |
|---|---|---|
| `1-overview` | 1 Overview | encoded by `uax11:ResolvedWidth` |
| `2-scope` | 2 Scope | encoded by `uax11:CharacterProperty` |
| `3-description` | 3 Description | encoded by `uax11:EastAsianWidthValue` |
| `4-definitions` | 4 Definitions | encoded by `uax11:EastAsianWidthValue`. The opening states the definitions, so the parent is a leaf |
| `4-1-relation-to-the-terms-x201c-fullwidth-x201d-and-x201c-halfwidth-x201d` | 4.1 Relation to the Terms Fullwidth and Halfwidth | encoded by `uax11:WidthCompatibilityPair` |
| `4-2-ambiguous-characters` | 4.2 Ambiguous Characters | encoded by `uax11:WidthResolution` |
| `4-3-variation-sequences` | 4.3 Variation Sequences | recorded. A wide request is ignorable when the font has no wide form, so the resolved width is not one value |
| `5-recommendations` | 5 Recommendations | encoded by `uax11:Recommendation`. The guidelines may be overridden, so they are not constraints |
| `6-classifications` | 6 Classifications | encoded by `uax11:Tailoring`. The opening permits a legacy-set tailoring and does not choose a set |
| `6-1-unassigned-and-private-use-characters` | 6.1 Unassigned and Private-Use Characters | encoded by `uax11:DefaultAssignment` |
| `6-2-combining-marks` | 6.2 Combining Marks | encoded by `uax11:AdvanceWidth`, which is disjoint with a property value |
| `6-3-data-file` | 6.3 Data File | recorded. The per-code-point table is EastAsianWidth.txt and is not copied |
| `6-4-adding-characters` | 6.4 Adding Characters | recorded. Assignments may change, and three sets are also called fixed for practical purposes, so neither closure is forced |

Parent of the numbered sections: `east-asian-width`. That parent is not a leaf. `4-definitions` is a leaf and the parent of 4.1, 4.2, and 4.3. `6-classifications` is a leaf and the parent of 6.1 through 6.4.

## Type / token

A default property value is an abstract individual. Stereotype `gufo:AbstractIndividualType`. The class is equivalent to the enumeration of the six values Ambiguous, Fullwidth, Halfwidth, Narrow, Wide, and Neutral.

A resolved width is an abstract individual, narrow or wide. It is disjoint with a default value. Wide and Fullwidth resolve to wide in either context. Neutral, Narrow, and Halfwidth resolve to narrow in either context. Ambiguous resolves to wide in an East Asian context and to narrow otherwise.

A recommendation is an abstract individual. The class is equivalent to the twelve guidelines in section 5. A recommendation is not a `markup:Constraint`, because the annex says the guidelines may be overridden.

A compatibility pair is an abstract individual, not a relator: the characters in the pair are not individuals of this ontology. Fullwidth and Halfwidth stay unary default values.

No character class is declared. The Unicode Standard, the character database, and UTS #51 are citations.
