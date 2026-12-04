# FERC natural gas reporting dimensions
## Architecture and engineering plan | Draft 0.4 | December 4, 2026

**Decision proposed.** Build a reusable dimensional model for the FERC natural gas financial reporting family. Derive the reporting distinctions from published sources, state the engineering judgments that turn those distinctions into durable identities, and attach an operator’s existing financial dimensions through a versioned mapping contract. Support operators with multiple regulated respondents, local account structures, and reporting calendars.

**First proof.** For one respondent and two reporting periods, resolve a continuing Account 254 regulatory liability to one durable identity. Show the source provision, local evidence, applicable version, and treatment of a changed description or reporting group. Repeat the resolution with a second operator fixture using different local keys. Success means the second integration requires only new mappings or evidence. A change to the shared model is a design finding to investigate.

**Delivery scope.** Prepare every applicable annual and quarterly gas schedule for each selected respondent and reporting period. The reusable schema covers dimensions, descriptive relationships, applicability, and evidence. Schedule preparation draws amounts, quantities, narratives, and supporting documents from the operator’s existing reporting systems and controlled workpapers. Dimensional design can proceed independently of the choice of preparation tool.

## 1. Establish the source baseline

Use the 2022–2026 production packages as a five-release comparison window. Use the applicable release for the reporting period under review. Follow references to earlier orders, instructions, or accounting guidance whenever they explain a provision that still matters. Record the oldest verified occurrence separately from the legal effective date.

| Source | Engineering use |
|---|---|
| Applicable regulations, orders, and general filing instructions | Establish respondent scope, filing tests, applicable periods, exemptions or waivers, and authority for reporting distinctions. Pin the edition or order and effective period. |
| Schedule instructions and tagging instructions | Extract the business distinction and its representation separately. Cite the schedule concept, label role, and exact passage in the selected release. |
| Taxonomy schemas, linkbases, validation rules, and rendering templates | Identify concepts, typed or enumerated axes, permitted members, and presentation uses. Record where a machine rule supports an interpretation or appears inconsistent with prose. |
| Operator-controlled documentation | Establish local business identity, source grain, effective date, and custody. Examples include a tariff record, chart of accounts, regulatory order, item register, or controlled workpaper. |
| PUDL crosswalks, public filings, and other implementations | Cross-check inventory and test assumptions. Keep the provenance of third-party interpretations visible. |

**Verified starting evidence.** The five packages each contain 86 schedule-instruction labels and 86 tagging-instruction labels in the two roles compared. Matching on concept and role and normalizing whitespace yields two text changes across four transitions. In 2023 the transmission-line ownership designation changed from an asterisk to a true/false indicator. In 2025 the income-statement instruction for accounts 412 and 413 extended its line range from 2–26 to 2–27. The 2024 and 2026 transitions had zero changes in this comparison. Reproduce these results as regression fixtures. They establish a narrow baseline for instruction text; taxonomy relationships, validation code, applicability rules, and standalone guidance each require a separate comparison.

**Acquisition contract.** Store the publication URL, issuing body, package revision, form entry point, reporting-period applicability, download timestamp, original bytes or durable artifact location, and SHA-256 hash. Preserve both versions when a publisher replaces a package at the same URL. Match provisions by stable concept identity and role where evidenced. Preserve the release-qualified QName, original markup, and text. Compare normalized copies, flag ambiguous renames for review, and record extraction failures. A missing parse result cannot silently close an existing requirement.

**Coverage reconciliation.** Seed the inventory from the existing workbench and reconcile it to each release’s form entry points, schedules, instructions, and renderer. Count schedules, templates, and instruction labels separately; they have different grains. Record shared, split, combined, and form-specific schedules explicitly. A blank crosswalk cell gets a reason such as pending research, absent in this release, or inapplicable to this form. Every in-scope schedule receives a disposition even if it introduces zero dimensions.

## 2. Determine applicability at respondent grain

Use the regulated respondent and reporting period as the unit of determination. Corporate size informs the need to support multiple respondents, overlapping tariffs, and reorganizations. The source provisions govern form assignment. Capture the major-company test and the separate nonmajor test with their own measure definitions, units, comparison operators, and three-year windows. The general instructions distinguish combined gas transported or stored for a fee exceeding 50 million Dth in each preceding year from the nonmajor test for gas sales or volume transactions exceeding 200,000 Dth in each preceding year. Link annual and quarterly obligations to the applicable class and form instructions. Source links appear in section 9.

Represent a determination with respondent ID, applicable reporting period, rule version, result, and reference to evidence. An operator may supply an evidenced determination from Regulatory Accounting. Storing the operational volumes or calculating them would be a separate scope decision. Preserve unknown when evidence is incomplete. Represent a waiver or exemption at its actual scope and effective period, with its authority. Keep corporate ownership history independent of the determination.

**Boundary checks.** Exercise equality at the threshold, one year below it, missing evidence for one year, and an ownership change while respondent identity continues. A failed major test leads to evaluation of the separate nonmajor test. A parent-company determination must never propagate automatically to each subsidiary.

## 3. Logical architecture and key contracts

| Object | Grain and contract |
|---|---|
| Source artifact and provision occurrence | One immutable edition of a document or package; one locatable passage or element within it. Record section, schedule, paragraph or concept and role, plus an exact retrieval path. |
| Requirement and requirement version | One independently testable reporting distinction or condition. Maintain durable requirement ID, version ID, effective interval if known, interpretation, and links to one or more provisions. Several releases may evidence the same version. |
| Dimension and attribute specification | One business identity; one attribute within its declared grain. Record identity scope, definition, allowed values where applicable, source justification, and attribute-level change policy. Label design assumptions explicitly. |
| Dimension identity and member version | One durable business identity and its successive descriptive states. A version key identifies a state; a durable key follows the same entity through change. An operator’s surrogate key stays local. |
| Relationship and mapping version | One evidenced association between identities, with role, scope, cardinality, and effective interval. Model respondent ownership, item-to-order references, or local-to-canonical mappings here when they can change independently. |
| Schedule usage | One occurrence of a dimension, attribute, or relationship under a versioned form requirement. Record form, schedule identity, qualifiers, and locator. This supports reuse across schedules and preserves historical presentation. |
| Reporting context | References to respondent, reporting period, form, release, and optionally a particular original or amended filing. Pin the mapping revision and evidence cutoff used to reproduce a historical interpretation. |

The family model should support traversal in both directions: from a source provision to the dimensions it justifies, and from a local mapped member back to the governing provision and evidence for that particular mapping. An XBRL axis is a candidate distinction. Decide whether it represents an entity, a member attribute, a role, a relationship, a code list, or a presentation detail before creating a dimension.

### Reference data, master data, and warehouse publication

Use DAMA-DMBOK2 Revised, chapters 10 and 11, as design guidance. FERC sources establish the reporting obligation. Operator evidence establishes local identities and relationships. The following contracts are project design decisions informed by DAMA. Record them in the existing dimension dictionary and mapping catalog.

| Discipline | Design decision | Evidence and test |
|---|---|---|
| Reference data management (RDM) | For each controlled vocabulary, identify the publisher, set identifier, code, definition, effective interval, retirement or replacement, and applicable source edition. Scope local codes to their operator and system. Version the crosswalk independently of either vocabulary. | For the same reporting period, distinguish a valid Account 254 mapping, an unknown local code, and a code used after retirement. Preserve the earlier mapping for replay. |
| Master data management (MDM) | For each entity requiring continuity, declare the identity scope, durable identifier, source aliases, and attribute-level evidence precedence. Use a registry cross-reference when the source systems already maintain the underlying records. Route ambiguous matches to the domain owner with supporting evidence. | Two local records can refer to one obligation. Two obligations can share the same label. Test both cases, preserve match evidence, and support reversal of an erroneous match without losing historical mapping revisions. |
| Data warehousing and BI | Publish conformed dimensions at a declared grain for schedule preparation and Power BI. Assign a surrogate key to each historical version and resolve the applicable key upstream. Establish agreement on meaning, scope, and time basis before reusing an enterprise dimension. | On a pinned reporting period and mapping revision, both consumers must resolve the same member and version. An item-level selection must leave account-only records unassigned. |

**Page 278 design example.** Account 254 is a member of an externally maintained account set. Each respondent-specific regulatory liability has a distinct identity supported by operator records. A change to the local account crosswalk, a correction to a liability’s identity, and a change in its amortization terms therefore have separate histories. A reporting dimension can publish attributes from both reference and master data. Its SCD behavior follows the meaning of each change.

**Stewardship in the pilot.** Regulatory Accounting interprets FERC definitions and applicability. The operator’s domain owner adjudicates disputed local identity and confirms the preferred source for each disputed attribute. Engineering implements temporal integrity, published keys, and replay. Record the decision, evidence, effective date, and affected members with the exception itself. Extend the existing pilot acceptance suite with retired-code lookup, alias collision, erroneous-match reversal, and cross-consumer resolution before approving the shared dimensions.

[DAMA-DMBOK2 Revised edition](https://dama.org/dama-dmbok2-revised-edition-faqs/) · [Publisher’s DAMA-DMBOK2 reference](https://technicspub.com/wp-content/uploads/2023/07/DAMA-DMBOK2.pdf)

### Power BI and Microsoft Fabric consumption

Design the dimensions for two consumers from the start. Schedule preparation needs reproducible mappings and evidence by filing period. A Power BI semantic model needs clear field names, consistent grain, and keys that filter the operator’s financial or operating data predictably. Both consumers should use the same published dimension definitions and member versions. Keep regulatory authority, identity rules, and the operator mapping contract portable across platforms.

| Modeling decision | Publication contract |
|---|---|
| Shared dimensions | Publish respondent, account, period, and regulatory item with a documented grain, data types, key, display label, identity scope, and change policy. Reuse existing enterprise dimensions where grain and meaning align. Document any narrower regulatory role. |
| Type 2 history | Publish a unique version key for relationships and a durable item ID for analysis across versions. Resolve the applicable version upstream using the documented business date and, for an as-filed view, the mapping revision pinned to that filing. Expose current and historical labels with explicit names. |
| Relationships | Specify cardinality, active filter path, and the applicable period or date role. Prefer single-direction filtering from a unique dimension key. Model genuine many-to-many associations explicitly and test them for duplicate attribution. |
| Grain compatibility | Allow a regulatory-item filter on operator data only when those rows can resolve to that item. An account balance shared by two liabilities supports analysis at account grain. More detailed analysis requires evidence assigning the underlying records to each liability. |
| Semantic usability | Expose accounting labels, respondent scope, calendar sort columns, and useful hierarchies. Hide technical join keys from ordinary field lists while retaining a traceable evidence reference. Identify unknown and inapplicable members distinctly. |
| Implementation choices | A Fabric warehouse or lakehouse can publish the dimension tables. Select physical storage and Power BI connection mode when deployment constraints are known. Maintain one version-controlled contract for keys, attributes, relationships, and compatibility across releases. |

[Microsoft guidance on Fabric dimension tables](https://learn.microsoft.com/en-us/fabric/data-warehouse/dimensional-modeling-dimension-tables) · [Power BI guidance on star schemas and historical dimension keys](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema/)

## 4. Candidate dimensions and sequencing

| Candidate | Grain or identity question | First evidence to examine |
|---|---|---|
| Respondent and reporting period | One regulated respondent; one reporting interval with an explicit month, quarter, or year role. Distinguish the filing quarter from the underlying month. | General instructions, respondent headers, pp. 299 and 521. |
| FERC account | One account under the applicable Uniform System of Accounts. Preserve account hierarchy and authority where required. | 18 CFR Part 201 and schedule account references. |
| Regulatory item | One respondent-specific regulatory asset or liability recognizable across reporting periods. Test whether both kinds can share one specification after the liability pilot. | pp. 278 and 232, regulatory citations, amortization terms, and item register. |
| Tariff rate schedule and delivery zone | One schedule under a respondent’s tariff; one zone within its documented scope. Test overlapping schedule codes, effective dates, and service with no separate zones. | pp. 299 and 309 and the applicable tariffs. |
| Gas function, activity, and applied rate type | Stable reporting categories where instructions justify them. Identify filer-defined categories and changes to local mappings. | p. 521 instructions, axes, rendered columns, and underlying months. |
| Additional candidates | Admit, reuse, combine, defer, or reject each proposed dimension with rationale. | Remaining annual and quarterly schedules, including Form 2-A-specific distinctions. |

Expand after the pilot in this order: p. 232 tests reuse across regulatory assets and liabilities; pp. 299/309 test tariffs, delivery zones, and conditional relationships; p. 521 tests controlled classifications and monthly reporting inside a quarter. Use the full schedule inventory to prioritize the remaining work. The candidate list is a starting hypothesis.

## 5. Historical change policy

Use half-open intervals, with the start included and the end excluded. Use reporting-period boundaries for period-defined provisions and legal effective dates where the source gives a date. Capture when the project first observed a version and when a reviewer accepted a mapping. Preserve uncertain effective dates as unknown; avoid substituting a download date. Pin historical mapping revisions wherever a later correction would otherwise change an as-filed interpretation.

| Event | Engineering treatment | Acceptance question |
|---|---|---|
| Identical instruction appears in another release | Add a provision occurrence; retain the existing requirement version. | Can we cite both editions without duplicating dimension history? |
| Instruction changes wording or representation | Classify the difference and record the decision. Create a new requirement, presentation, or mapping version when its behavior changes. | Does the 2023 asterisk change leave a continuing pipeline asset’s identity intact? |
| Internal transcription error | Type 1 correction to the curated attribute with a retained audit entry and prior mapping revision where needed. | Can a reviewer explain the correction and reproduce the previous interpretation? |
| Historically meaningful descriptive change to a continuing entity | Type 2 member version using the evidenced business-effective date. | Does a lookup on either side of the boundary return exactly one valid version? |
| New obligation, split, merger, or replacement | Assign new durable IDs when the evidence supports distinct identities. Record predecessor/successor relationships. | Can the model explain which entity ceased and which continued or began? |
| Ownership, classification assignment, or local mapping changes | Version the relationship at its own grain. | Can ownership change without generating unrelated respondent, account, and item versions? |
| Item is regrouped on a filing | Preserve the reporting-period presentation relationship and supporting evidence. | Can one minor-items line represent several continuing items across periods? |
| Backdated evidence or amended filing | Preserve the prior interpretation and its knowledge cutoff; add a revised mapping or assertion. | Can both “as originally understood” and “as subsequently corrected” be reproduced? |

Enforce uniqueness of durable keys within their identity scope, nonoverlapping versions for single-valued relationships, and explicit many-to-many roles where the source permits them. Distinguish unknown, pending evidence, and affirmatively inapplicable. An unresolved identity should remain visible in the coverage report.

## 6. Operator integration contract

Ask the operator for dimension definitions, source grain, key stability, dated extracts or as-of views, and a small set of attributable examples. Start with read-only metadata or sanitized fixtures. Each adapter connects the participating operator’s existing financial reporting dimensions. Keep respondent names, cost centers, Oracle keys, and local chart structures out of shared regulatory definitions.

| Adapter field group | Minimum content |
|---|---|
| Source identity | Operator namespace, source system and object, local business key, key scope, local version or effective dates. |
| Target identity | Canonical dimension, durable member ID, relationship role, and any discriminator needed for an unambiguous match. |
| Resolution | Direct, derived by documented rule, supplemented from another source, ambiguous, or missing. Distinguish unmapped from inapplicable. |
| Evidence and time | Locator or controlled reference, mapping rule and revision, business effective interval, evidence observed date, and reviewer decision when interpretation is needed. |

**Cardinality rule.** Several local accounts can map to the same FERC account when evidence supports that correspondence. A local account containing several liabilities needs an additional discriminator, such as a regulatory-item ID or an attributable workpaper reference. A one-to-many account mapping alone cannot identify the individual item. Surface the gap at that grain.

**Fit assessment.** Report the results by dimension, respondent, and period. Show directly reusable identities, derived mappings, supplemental sources, and unresolved cases. Keep source and disposition visible for each case. The result should tell Finance exactly which parts of its reporting schema can plug in and where to investigate.

## 7. Account 254 pilot and acceptance suite

Select one respondent with two available reporting periods and one identifiable continuing liability. Obtain the applicable release, page 278 instructions and tagging labels, one source authorization for the item where available, local account mapping, and evidence that links the same item across periods. A public filing can confirm the reported description. A workpaper or item register may be needed to establish continuity beneath a grouped line.

| Scenario | Expected result |
|---|---|
| Same item in both periods, same description | One durable item ID; both periods resolve and cite their supporting evidence. |
| Same obligation, revised display wording | Retain the ID. Classify the change using the attribute policy and record the reason. |
| Amortization terms revised under a documented order | Retain the ID where the obligation continues; preserve terms and order references as of each applicable date. |
| Two obligations share one account or the same text label | Keep separate identities when evidence distinguishes them. Leave the match unresolved when evidence is insufficient. |
| Separately displayed item later grouped with minor items | Preserve the item and the period-specific grouping. Do not infer item-level continuity from a grouped label alone. |
| Retroactive mapping correction | Reproduce both the original resolution and the revised one with their evidence cutoffs. |
| Second operator reuses a local code for a different item | Resolve using operator and respondent scope; shared definitions and release history remain reusable. |
| Identical source package processed twice | Identical memberships, relationships, and source references; zero duplicate versions. |

**Semantic-model acceptance.** Use a small operator-provided or synthetic set of dated record keys to exercise the proposed relationships. Across two periods, filtering on the durable regulatory-item identity must retrieve both applicable versions. Selecting one version must retrieve only the records mapped to it. An account-only record must remain unassigned at item grain. Verify filter direction and version-key uniqueness, and compare the matched record IDs with the schedule-preparation lookup for the same respondent, period, and mapping revision. This test requires no financial measures or new fact tables.

Use genuine examples when available and label synthetic edge cases. A synthetic second operator proves the contract handles different keys. Stronger portability evidence requires a real second operator or independently sourced respondent dataset. Use fixtures while operator evidence is pending and record which integration claims still require real data.

## 8. Delivery sequence and completion gates

| Stage | Work and dependency | Deliverable and exit evidence |
|---|---|---|
| 1. Baseline and inventory | Pin the five packages, general instructions, and historical authority. Import the workbench schedule catalog. | Source manifest, extraction inventory, comparable instruction sets, four release diffs, and documented coverage gaps. Replay reproduces the two known changes. |
| 2. Applicability and requirements | Resolve respondent/form/period scope; decompose pilot instructions into testable provisions. Can begin as sources are pinned. | Applicability matrix and source-to-requirement register. Each determination has an authority, period, and evidence state. |
| 3. Logical specification | Define respondent, period, account, and liability item first. Establish keys, cardinalities, change policies, and source locators. | Dimension dictionary, relationship diagram, and decision log. Each pilot attribute has an evidence or design basis. |
| 4. Reference implementation | Build a small relational implementation and repeatable loader. Choose the database from the workbench’s existing tools. | Version-controlled schema, constraints, fixture data, temporal lookup queries, and automated regression tests. Repeat runs can be compared. |
| 5. Operator pilot | Map the two periods; identify gaps; exercise a second operator fixture. Depends on stage 3. Fixture preparation can run alongside stage 4. | Mapping catalog, test results, exception register, and an evidence trail from source instruction through local item identity. |
| 6. Expand coverage | Extend to the next schedules and reconcile Form 2-A and 3-Q Gas differences explicitly. | Updated matrix showing covered, pending, inapplicable, or no dimension required. Record why each new object was necessary. |
| 7. Prepare a complete period | Apply the respondent-specific inventory to a selected close. Populate every required schedule and route exceptions to their owners. | A reviewable schedule package and coverage register that satisfy the completion criteria below. |
| 8. Release maintenance | Run the same source and impact comparison when a final package or relevant order changes. Track drafts separately. | Reproducible release manifest, impacted requirements and dimensions, migration decisions, and successful replay of prior pilot periods. |

**Critical path.** Verified provision → dimension grain and durable identity → historical change policy → operator mapping → two-period replay. The most consequential dependency is evidence for continuity of the regulatory item. Resolve that before investing in a broad physical schema. Discovery of a missing local identifier is a valid pilot finding.

**Decision ownership.** Engineering owns source capture, reproducibility, keys, constraints, and tests. Regulatory Accounting resolves disputed filing interpretations and confirms applicability or exceptions for a real respondent. The owner of the operator’s financial data confirms local identity and lineage. Record a decision only where the evidence leaves a consequential choice.

**First work package.** Produce one replayable slice containing the five-release manifest, the transmission-line and income-statement regression examples, the page 278 provision register, the four pilot dimension definitions, and fixtures for two periods. Demonstrate a historical lookup and an unresolved match before extending coverage. Estimate the remaining effort after this slice exposes the actual rate of manual interpretation.

### Schedule preparation and handoff

Start with the full form inventory for the selected respondent, period, and effective release. Record whether each schedule applies, the basis for any exclusion or waiver, and the owner of any open determination. For each applicable schedule, identify the inputs, source periods, mappings, units, prior-period comparatives, footnotes, supporting evidence, and checks required by its instructions. Include narrative schedules and supporting exhibits where applicable.

Deliver a human-reviewable schedule package in the format used by the operator’s preparation team. Confirm that every expected schedule is accounted for, required content is populated or explained under the governing instructions, and applicable cross-schedule checks have been resolved. Record the preparer, review disposition, and source versions so a reviewer can reproduce the package. Open applicability questions and unresolved required content keep the package in draft.

### Optional electronic filing extension

Preserve release-qualified concept references, period and unit definitions, axis mappings, filing-level identifiers, and source lineage where relevant. A later project could use an approved preparation package to generate an XBRL instance, validate it against the applicable release, compare the rendered filing to the reviewed schedules, and handle authorized submission and acceptance receipts. Feasibility of automated submission depends on the filing channel and permissions available at implementation time.

## 9. Source and precedent register

- FERC jurisdiction, form descriptions, general instructions, historical guidance, and associated orders. [Natural gas industry forms](https://www.ferc.gov/industries-data/natural-gas/industry-forms) · [General filing instructions](https://www.ferc.gov/sites/default/files/2022-08/Form2-2A-2-3Q-Instructions-20220804.pdf) · [18 CFR Part 260](https://www.ecfr.gov/current/title-18/chapter-I/subchapter-G/part-260) · [18 CFR Part 201](https://www.ecfr.gov/current/title-18/chapter-I/subchapter-F/part-201)
- FERC production package history and change notices. [Taxonomy history](https://ecollection.ferc.gov/taxonomyHistory) · [Annual update process](https://www.ferc.gov/annual-taxonomy-update) · [eForms notices](https://www.ferc.gov/filing-forms/eforms-refresh)
- Production Form 2 family packages used for the comparison. [2022, revision 689](https://ecollection.ferc.gov/api/TaxonomyHistory/TaxonomyPackage/689) · [2023, revision 977](https://ecollection.ferc.gov/api/TaxonomyHistory/TaxonomyPackage/977) · [2024, revision 1097](https://ecollection.ferc.gov/api/TaxonomyHistory/TaxonomyPackage/1097) · [2025, revision 1291](https://ecollection.ferc.gov/api/TaxonomyHistory/TaxonomyPackage/1291) · [2026, revision 1346](https://ecollection.ferc.gov/api/TaxonomyHistory/TaxonomyPackage/1346)
- Independent crosswalk and executable validation precedent. Compare against the official package selected for the reporting period. [Catalyst Form 2 schedule index](https://github.com/catalyst-cooperative/agent-skills/blob/main/skills/pudl/assets/ferc2_schedules.json) · [XBRL US page 278 rule](https://github.com/xbrlus/ferc-validation-rulesets/blob/fd25a7359bdd1a1fe3af9db03fe89306ffedc920/Form2/source/F2-278.xule)

**Open at draft date.** The two-period operator source sample, its local key definitions, the particular respondent’s applicability evidence, and access to a real second operator have yet to be established. The pilot tests these assumptions. The design can advance on public sources and clearly marked fixtures in the meantime.
