Write verdicts for the requested (note, criterion) pairs listed below.

Reading scope for this job:
- All target note contents and review criteria are included below. Do not read them from disk.
- For semantic grounding or consistency checks, follow only links that appear in a target note.
- When following a markdown link from a target note, use that note's pre-resolved path table below instead of searching for targets by name.
- Ignore review backups, workshop copies, and historical artifacts unless a target note links to them explicitly.

Output contract for this job:
- Write exactly one markdown document to `kb/reports/review-jobs/review-job-15/job-output.md`.
- Do not invoke review helper scripts while writing the job output.
- Use exactly one block per requested (note, criterion) pair.
- Use these exact sentinels for every block:
  === PAIR REVIEW START: <note-path> :: <criterion-path> ===
  === PAIR REVIEW END: <note-path> :: <criterion-path> ===
- Inside each block, include exactly one final result line: `## Result: PASS`, `## Result: WARN`, `## Result: FAIL`, or `## Result: ERROR`. Use ERROR only when you cannot produce the contracted verdict; it fails the whole job and is not an outcome. Do not use aliases such as Verdict, Outcome, INFO, OK, or UNKNOWN.
- Make the result line the last non-empty line inside each block.
- End output after the final block.

Requested pairs for this job:
- kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md :: kb/covid/notes/COLLECTION.md (review job id: 15)

Pre-resolved markdown links by target note:

### kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md

Resolved markdown links:
- [Andersen et al. 2020](../sources/andersen-2020-proximal-origin-sars-cov-2.md) -> kb/covid/sources/andersen-2020-proximal-origin-sars-cov-2.md
- [Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md) -> kb/covid/sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md
- [WHO-China 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) -> kb/covid/sources/who-2021-global-study-origins-sars-cov-2-china-part.md
- [ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) -> kb/covid/sources/odni-2023-updated-assessment-covid-19-origins.md
- [Andersen et al. 2020, "Proximal Origin"](../sources/andersen-2020-proximal-origin-sars-cov-2.md) -> kb/covid/sources/andersen-2020-proximal-origin-sars-cov-2.md
- [WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) -> kb/covid/sources/who-2021-global-study-origins-sars-cov-2-china-part.md
- [ODNI declassified assessment 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) -> kb/covid/sources/odni-2023-updated-assessment-covid-19-origins.md
- [Whether SARS-CoV-2 arose from zoonotic spillover or a laboratory-associated incident](whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) -> kb/covid/notes/whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md

Target note contents (authoritative for this job):
=== note: kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md ===
---
description: The RBD and furin cleavage site, read by Andersen et al. as consistent with natural selection and by Segreto & Deigin as equally consistent with lab manipulation — the sharpest contested genomic joint
type: kb/types/note.md
tags: [covid-case, position-map, genomics]
---

# Whether the furin cleavage site and RBD are evidence of laboratory manipulation

The same two genomic features of SARS-CoV-2 — the receptor-binding domain (RBD) of the spike protein, and the polybasic furin cleavage site at the S1/S2 junction — are read by one party as evidence against deliberate engineering and by another party as equally consistent with it. Neither party disputes the underlying sequence data; they dispute what the sequence data is more consistent with. This note maps that joint: the two direct readings of the same features (Andersen et al. 2020 vs. Segreto & Deigin 2021, the latter a point-by-point rebuttal of the former), plus the institutional layer's own, narrower "was it engineered" assessments. No position here is asserted in this collection's own voice, and no reading is adjudicated. Note also the scope distinction both direct parties observe: "engineered" and "involved in a lab incident" are separate questions — a natural-sequence virus could still reach humans via a lab-associated incident (e.g. through field-sample collection or an animal-passage accident), so this note's genomic-engineering joint does not by itself settle the broader spillover-vs-lab-incident question mapped in the root note.

## Andersen et al. 2020: the features are consistent with natural selection

Andersen, Rambaut, Lipkin, Holmes & Garry's Nature Medicine correspondence states its headline conclusion: "Our analyses clearly show that SARS-CoV-2 is not a laboratory construct or a purposefully manipulated virus" ([Andersen et al. 2020](../sources/andersen-2020-proximal-origin-sars-cov-2.md), headline claim, verbatim).

On the RBD, the paper's argument (own-words layer, since the snapshot does not carry this passage verbatim) is that the RBD appears optimized for binding human ACE2 via a solution structurally different from what computational models had predicted would be optimal — which the authors read as evidence of natural selection rather than deliberate design, on the reasoning that a designer would more likely have used an already-known optimal binding solution ([Andersen et al. 2020](../sources/andersen-2020-proximal-origin-sars-cov-2.md), "The two genomic features the argument rests on", paraphrase layer).

On the furin cleavage site, the paper argues it "can plausibly arise through known natural evolutionary mechanisms (recombination, insertion/deletion mutation)" and has analogues in other virus families such as avian influenza hemagglutinin (same location, paraphrase layer). The paper frames its overall backbone claim more strongly: "the genetic data irrefutably show that SARS-CoV-2 is not derived from any previously used virus backbone" ([Andersen et al. 2020](../sources/andersen-2020-proximal-origin-sars-cov-2.md), "The two-scenario framing", verbatim).

The paper's own conclusion hedges the strength of this reading while restating it: "Although the evidence shows that SARS-CoV-2 is not a purposefully manipulated virus, it is currently impossible to prove or disprove the other theories of its origin described here. However, since we observed all notable SARS-CoV-2 features, including the optimized RBD and polybasic cleavage site, in related coronaviruses in nature, we do not believe that any type of laboratory-based scenario is plausible" ([Andersen et al. 2020](../sources/andersen-2020-proximal-origin-sars-cov-2.md), Conclusion, verbatim). The paper explicitly scopes its own claim to deliberate engineering, addressing "only whether the genome shows deliberate engineering, not the broader accidental-lab-incident question" (same snapshot, framing note, paraphrase layer).

## Segreto & Deigin 2021: the same features could equally be lab manipulation

Segreto & Deigin's BioEssays paper takes the same two features and argues the opposite reading is at least equally available. Their abstract states it directly: "Both cleavage site and specific RBD could result from site-directed mutagenesis, a procedure that does not leave a trace" ([Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md), Abstract, verbatim). Their introduction frames the joint acquisition of both features as the crux: "The acquisition of both unique features by SARS-CoV-2 more or less simultaneously is less likely to be natural or caused only by cell/animal serial passage" (same, "Verbatim passages", verbatim).

On the furin cleavage site specifically, the paper's central technical claim (own-words layer) is that the site is created by a 12-nucleotide insert (TCCTCGGCGGGC) coding for PRRA, and argues three features of this insert are more typical of lab-synthesized sequence than natural mutation: (a) the insert's two adjacent CGG arginine codons are each individually rare (~5% of arginine codons in SARS-CoV-2/RaTG13), and this doubled CGG-CGG pairing is otherwise unseen elsewhere in the genome; (b) the insert is not in-frame with the surrounding RaTG13/MP789 sequence, which the authors argue rules out the natural insertion mechanisms (polymerase slippage, releasing-and-repriming) that tend to preserve reading frame; and (c) no known SARS-related beta-coronavirus has ever been found carrying a furin cleavage site for natural recombination to have drawn the 4-amino-acid block from ([Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md), "§6 The furin cleavage site", paraphrase layer).

On the RBD, the paper argues it is nearly identical to the pangolin strain MP789's RBD at all five critical binding residues (versus RaTG13 sharing only one), and that natural recombination between a pangolin CoV and a RaTG13-like bat CoV to produce this match would require the two viruses to co-infect the same cell in the same organism — which the authors call improbable given low pangolin population density and CoV scarcity in pangolins — offering a lab-assembled chimera (bat backbone + pangolin RBD) as an alternative explanation for the same match (same snapshot, "§5 Shared RBD with pangolin CoV", paraphrase layer).

The paper's rebuttal of Andersen et al. is direct and names its target. Segreto & Deigin quote Andersen et al.'s own claim about the cleavage site's uncertain function — "Andersen et al. state that 'the functional consequence of the polybasic cleavage site in SARS-CoV-2 is unknown'" — and quote Andersen et al.'s backbone claim — "Andersen et al. also state, based on the work of Almazan et al., that 'the genetic data irrefutably show that SARS-CoV-2 is not derived from any previously used virus backbone'" ([Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md), "Verbatim passages" — Segreto & Deigin quoting Andersen et al. 2020, verbatim quotation of a quotation; the underlying Andersen claim is independently confirmed verbatim in the Andersen 2020 snapshot itself). For each quoted claim, Segreto & Deigin argue (own-words layer) that it rests on an assumption that does not hold given the range of manipulation techniques and unpublished strain collections plausibly available to WIV-affiliated researchers — e.g., that manipulation would necessarily follow a calculation-first design process, or that all candidate backbones existing before the outbreak are already known and published (same snapshot, "§7 Critique of 'The Proximal Origin of SARS-CoV-2'", paraphrase layer).

The paper's stated bottom line: "On the basis of our analysis, an artificial origin of SARS-CoV-2 is not a baseless conspiracy theory that is to be condemned and researchers have the responsibility to consider all possible causes for SARS-CoV-2 emergence," and separately: "Genetic manipulation of SARS-CoV-2 may have been carried out in any laboratory in the world with access to the backbone sequence and the necessary equipment and it would not leave any trace" ([Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md), Conclusions and outlook, verbatim).

## The institutional read: a narrower, separate "was it engineered" question

Two official bodies address deliberate engineering specifically — not the broader accidental-lab-incident question, and not with the same argument-by-argument engagement as Andersen or Segreto & Deigin.

**WHO-China joint study 2021** scoped deliberate engineering out of its analysis entirely, attributing that exclusion to third parties rather than performing its own genomic assessment: "We did not consider the hypothesis of deliberate release or deliberate bioengineering of SARS-CoV-2 for release, the latter has been ruled out by other scientists following analyses of the genome" ([WHO-China 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md), "Introduction through a laboratory incident", verbatim). This is a second-hand claim within the WHO-China report itself — the report names no specific scientists or papers for the "ruled out" attribution, so this note cannot verify which analyses the report means; it plausibly draws on arguments of the Andersen-et-al. type, but the report does not say so.

**US ODNI declassified assessment 2023** treats engineering as a question the IC addresses independently of its (separately divided) exposure-pathway assessment: "Most agencies also assess with low confidence that SARS-CoV-2 probably was not genetically engineered; however, two agencies believe there was not sufficient evidence to make an assessment either way" ([ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md), Key Takeaways, verbatim). The body text attributes the reasoning: "Most IC analysts assess with low confidence that SARS-CoV-2 was not genetically engineered, citing the presence of furin cleavage sites and receptor-binding features in naturally occurring coronaviruses" ([ODNI 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md), "On genetic engineering", paraphrase layer — this is the snapshot's own-words summary of the body section, not a verbatim quotation of that specific sentence). The same document is explicit that engineering and lab-associated-incident are separate IC questions: it simultaneously holds "not genetically engineered" (most agencies, low confidence) alongside one IC element assessing "with moderate confidence that the first human infection with SARS-CoV-2 most likely was the result of a laboratory-associated incident, probably involving experimentation, animal handling, or sampling by the Wuhan Institute of Virology" (same snapshot, Key Takeaways, verbatim) — i.e. a natural-sequence virus reaching humans via a lab-associated incident is, on the IC's own framing, not a contradiction.

## What depends on what

- Both direct parties (Andersen et al.; Segreto & Deigin) look at the *same* two features — the RBD's binding-residue match to a pangolin coronavirus, and the furin cleavage site's insert — and reach opposite readings of what is "more consistent with." Neither claims the other's underlying sequence data is wrong; the disagreement is about which generative process (natural evolution/recombination vs. site-directed mutagenesis/chimera construction) better explains the same observed sequence.
- Segreto & Deigin's rebuttal depends on specific readings of Andersen et al.'s wording (the "functional consequence... is unknown" and "irrefutably show... not derived from any previously used virus backbone" quotes) — a reader who wants to independently evaluate that rebuttal would need to check those quotes against the Andersen source directly, which this note's citations enable but do not substitute for.
- The WHO-China and ODNI institutional reads sit downstream of, but do not fully cite, the direct genomic debate: WHO-China defers to unnamed "other scientists"; ODNI cites the general fact that furin sites occur in natural coronaviruses without engaging Segreto & Deigin's specific codon-usage and reading-frame arguments (or vice versa) in the captured text.
- This joint is narrower than the case's root question: resolving "engineered or not" does not resolve "spillover or lab incident" — a non-engineered SARS-CoV-2 could still have reached humans through a lab-associated incident (e.g. field-sample collection, animal-passage work, or a sampling accident), a distinction both Andersen et al. and the ODNI assessment draw explicitly.

## Gaps in this map

- No captured source directly rebuts Segreto & Deigin's codon-usage and reading-frame arguments point-by-point (as Segreto & Deigin do to Andersen et al.); this note cannot represent a zoonotic-side direct reply to the 2021 BioEssays paper because none is yet captured.
- The RmYN02 natural-furin-precedent dispute that Segreto & Deigin raise against a "rival claim" (Zhou et al.) is summarized in this note only from the Segreto & Deigin side; the primary Zhou et al. RmYN02 claim is not captured in this collection.
- Neither WHO-China's "ruled out by other scientists" attribution nor ODNI's "citing the presence of furin cleavage sites... in naturally occurring coronaviruses" names the specific analyses or papers behind those institutional summaries in the captured text — both are second-hand or compressed characterizations this note cannot trace further without additional capture.
- A market-epicenter companion note (mapping the epidemiological track) and an official-assessments companion note (mapping the institutional layer's full spillover-vs-lab-incident postures, not just the narrower engineering question) are anticipated as this casebook grows but are not yet written.

---

Sources:

- [Andersen et al. 2020, "Proximal Origin"](../sources/andersen-2020-proximal-origin-sars-cov-2.md) — evidence: the not-purposefully-manipulated argument for the RBD and furin cleavage site
- [Segreto & Deigin 2021](../sources/segreto-deigin-2021-genetic-structure-sars-cov-2-lab-origin.md) — evidence: the site-directed-mutagenesis reading of the same features, and the direct rebuttal of Andersen et al.
- [WHO-China joint study 2021](../sources/who-2021-global-study-origins-sars-cov-2-china-part.md) — evidence: deliberate engineering scoped out as "ruled out by other scientists," attribution unnamed
- [ODNI declassified assessment 2023](../sources/odni-2023-updated-assessment-covid-19-origins.md) — evidence: most agencies assess "not genetically engineered" at low confidence, two unable to assess, engineering treated as separate from the lab-incident question

Relevant Notes:

- [Whether SARS-CoV-2 arose from zoonotic spillover or a laboratory-associated incident](whether-sars-cov-2-arose-from-zoonotic-spillover-or-a-lab-incident.md) — root position map; this note is the companion for "the sharpest contested joint" named there


Requested review criteria (authoritative for this job):
=== criterion: kb/covid/notes/COLLECTION.md ===
This is a collection-conformance gate. The gate is the authoring contract
(COLLECTION.md) of the collection the note lives in: conventions and routing
rules, not a Failure mode / Test procedure.
The embedded contract below is the authoritative gate text for this pair.
Judge whether the note follows the collection's authoring conventions:
placement, title and description conventions, quality goal, and outbound linking rules.
If the COLLECTION.md carries a `## Review` section, treat it as the operative test.
- PASS: the note follows the collection's conventions.
- WARN: the note conforms overall, but specific conventions go unmet; name each unmet convention as a finding.
- FAIL: the note does not follow the collection's conventions: wrong placement, or its conventions are systematically unmet.
Structural checks (frontmatter fields, schema conformance) are the deterministic validator's job; do not re-check them here.
The note's conformance to its type spec is the type-conformance pair's job; judge only what the collection contract asks beyond the type contract.
# Writing conventions for kb/covid/notes/ (dialectical/evidential contract)

## Text contract and neutrality goal

This collection is the casebook for the COVID-19 origins case: the contested question of whether SARS-CoV-2 originated from a zoonotic spillover (e.g. at the Huanan market) or a laboratory-associated incident (e.g. connected to the Wuhan Institute of Virology), and the dueling lines of genomic, epidemiological, and circumstantial evidence each side marshals.

This collection uses Commonplace's dialectical/evidential text-contract profile. It is neither `kb/notes/`'s theoretical profile nor `kb/reference/`'s descriptive profile: those are first-person-committed collections whose quality bar is "is this claim true?" This collection's quality bar is **does this note faithfully represent the state of contestation, with every position sourced and attributed?** It is not "is this claim true?" and not "do I still believe this?" — it is a stance-neutral map of a live public disagreement, deliberately refusing to average the disagreement away or resolve it inside this collection. Few controversies punish averaging as visibly as this one: the same body of evidence has produced confident, opposite public verdicts (e.g. competing structured analyses from Rootclaim-style adversarial collaborations and independent virologists), and the value of a casebook here is keeping that disagreement structurally visible rather than laundered into one confident answer.

In discourse terms this is *report* mode with **mandatory evidentiality**: every proposition here is an assertion about an assertion (who said what, on what basis), not a first-person argument. If a note starts asserting on its own authority — even implicitly, by omitting who holds a position — it has drifted out of this collection's contract.

Adjudicating which origin hypothesis is actually correct is explicitly **out of scope for this collection**. If that ever happens for this case, it is a separate, clearly labeled downstream layer — not something folded into a casebook note.

## Title convention

**Topical titles, not claim titles.** Unlike `kb/notes/` (claim-as-title: "since [title] reads naturally as prose"), a title here names a sub-question or a position-holder's stance as a topic, not an assertion this collection itself is making. A casebook node must not assert.

- Good: "Whether the furin cleavage site is evidence of laboratory manipulation", "The market-centered phylogenetic case for zoonotic origin", "DRASTIC's case for a WIV-associated leak"
- Avoid: "SARS-CoV-2 originated in a laboratory" — that phrasing asserts a verdict in the collection's own voice, even if it accurately summarizes one party's position. Attribute it instead: title the note by the topic, and attribute the verdict to its holder in the body.

## Attribution requirement (mandatory evidentiality)

Every proposition in this collection must carry, as structure, not prose color:

1. **An attributed asserter** — who holds this position (a named individual, institution, or paper — e.g. "the WHO-China joint study", "Alina Chan", "the Rootclaim debate position"), kept separate from any judgment about whether the position is correct. Party/position attribution is what lets the map stay neutral: "asserted by [proponent of zoonotic origin]" and "asserted by [proponent of lab origin]" sit side by side without either being the note's own voice.
2. **A source-span citation** — a pointer at the exact passage the proposition rests on, not just a link to the source file as a whole, so a reader (or a review pass) can verify the cited passage still says what the proposition claims it says.

On citation granularity — **adopt the convention proven on the black-hole and egg cases** (see `kb/notes/citation-granularity-is-capped-by-capture-fidelity.md`). Every attributed proposition carries three parts:

1. **File-level link** to the snapshot in `../sources/`, plus
2. **A prose locator** — the section/heading (or the source's own section number, figure, or paragraph) the proposition rests on, plus
3. **A grounding-layer marker** — *verbatim* (quote it, only when the snapshot carries it verbatim); *paraphrase layer* (grounded in the snapshot's own-words summary — say so, no quotation marks; the authoritative text is the sibling artifact); or *second-hand* (the captured text is itself another party's restatement — name the intermediary).

This case makes the second-hand and correlated-evidence problems especially acute: an intelligence assessment characterizing classified evidence, a journalist relaying a scientist's private message, or three "independent" analyses reusing the same Huanan-market metagenomic dataset are each a fidelity or independence hazard the citation must expose rather than hide. Capture load-bearing passages into a snapshot's verbatim layer at ingest time; citation granularity downstream is capped by capture fidelity, not link syntax.

## Review

For collection-conformance review, treat the following as the operative test. Structural checks owned by the note type or deterministic validator are out of scope.

- The title is topical or explicitly names a position holder; it does not state a verdict in the collection's own voice.
- Every substantive proposition names the person, institution, document, or party asserting it. Synthesis, dependency, and gap sections receive the same scrutiny as position summaries. **Proximity to a citation does not confer attribution.** A sentence that characterizes an argument's strength, sufficiency, or fate — "narrows but does not close," "answers the objection," "conceded the point," "rather than settled in their favor" — is the collection's own voice whenever those words are the note's rather than the cited passage's, however well-cited the neighbouring sentence is. Do not accept the charitable reading that such a gloss merely "restates" or "is grounded in" the adjacent source: ask whether the cited passage itself performs that evaluation. If it does not, the bullet is unmet. An unavoidable analytical observation must be explicitly labelled as the note's own.
- Every evidential citation points to a file under this case's `sources/` and carries a prose locator plus an accurate grounding-layer marker (`verbatim`, `paraphrase layer`, or `second-hand`). A casebook note, root note, or workshop artifact may orient navigation but may not enter the evidence chain as a source.
- Competing positions are represented with comparable interpretive care. Do not demand equal word counts, and do not settle for counting headings — one heading per side can still be asymmetric. **Judge by evidential grade:** weaker-grade material (a press-reported rebuttal, a second-hand restatement, an institutional press quote) placed *inside* a position's own section borrows that section's authority and inflates the side it favours; grade-mixed material belongs in its own marked section. Also flag loaded evaluative vocabulary, an objection paraphrased more weakly than its source, and a favored position presented as the unmarked frame.
- The note preserves uncertainty, evidence-independence, and provenance boundaries. It does not silently upgrade a paraphrase to a quotation, a second-hand report to a primary assertion, correlated analyses to independent evidence, or an attributed confidence judgment to the collection's own confidence.

## Maintenance semantics

The maintenance question for a note here is **"is this still an accurate map of the debate?"** — not "do I still believe this?" A note goes stale when:

- the attribution stops matching what the party actually asserts (they've since restated, retracted, or updated their position — this case in particular has seen public position changes as new evidence and declassified assessments emerged), or
- a new sourced position emerges that the current map doesn't represent.

A note does *not* go stale because a maintainer's personal view of the origin question changed, or because one position currently has more institutional or public support. Adjudicating which position is winning is exactly the kind of judgment this collection does not perform — that would show up (if it shows up anywhere) in the separate downstream assessment layer, not as a maintenance trigger here.

## Link grammar (provisional — first cut, expected to change)

This section is deliberately unfinished. A polished dialectical/argument-mapping link vocabulary (`supports`, `rebuts`, `undercuts`, `is-evidence-for`, `depends-on`, `correlated-with`/`independent-of` in the Toulmin/IBIS tradition) is a candidate worth watching here too — this case in particular has correlated-evidence clusters (e.g. multiple analyses reusing the same underlying market-sample dataset) where an `independent-of`/`correlated-with` distinction could matter a lot for how much weight a cluster of "independent" citations should carry — but it is **not decided**. Do not invent or adopt a full label ontology before the first worked case has actually needed it; grow the vocabulary from demonstrated need, the same way Commonplace's own collections do (collection-owned link semantics).

Until then:

- Use Commonplace's ordinary link mechanics (inline for strongest commitment with a connective word, footer for labelled links: `- [title](path) — label: context phrase`).
- Prefer plain, self-explanatory labels over inventing new ones (e.g. `see-also`, or a plain-language footer phrase describing the relationship) until a real recurring need justifies a typed label.
- If this case's first worked notes reveal that a `depends-on` or `contradicts`-style edge is genuinely load-bearing, propose it locally here first, use it, and log it to `backlog-to-commonplace.md` as a type/instruction gap once it has proven itself — don't presuppose the vocabulary now.

## Types

Plain `note` type only (`kb/types/note.md`). No new type or schema is introduced by this contract — the dialectical/evidential requirements above (attribution, source-span citation, topical titling) are conventions enforced by this `COLLECTION.md`, not by frontmatter schema, until a worked case demonstrates a need for more structure.

## Outbound links

Scan `../sources/` (this case's captured material) for citation targets, and the global `kb/notes/` for transferable methodology this casework might already rely on. Case namespaces are isolated — do not link into `kb/lhc/` or `kb/eggs/`. Do not link into `kb/work/` or `kb/instructions/`.

## What does NOT belong here

- Captured source material → `../sources/`
- A verdict on which origin hypothesis is actually correct → out of scope for this collection entirely; a separate, labeled downstream layer if it ever exists
- Material for the black-hole or egg/cholesterol cases → their own case namespace
- Transferable claims about KB methodology this casework surfaces → global `kb/notes/` (and log the need in `backlog-to-commonplace.md` if it's framework-relevant)


Output template:
=== PAIR REVIEW START: kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md :: kb/covid/notes/COLLECTION.md ===
### Summary
<short paragraph>

### Findings
- <severity>: <finding>

### Suggested Revision
<optional; omit if not needed>

## Result: PASS|WARN|FAIL|ERROR
=== PAIR REVIEW END: kb/covid/notes/furin-cleavage-site-and-genomic-features-contested-joint.md :: kb/covid/notes/COLLECTION.md ===
