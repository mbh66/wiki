---
title: "Already in Law Scan"
description: "Reusable deep research instructions that build a register of the law already supporting nature-based solutions and the BioConomy principles in a bioregion, one row per provision, with evidence of whether each is used."
aliases: ["already in law scan", "legal basis scan", "legislation register prompt", "bioregional law scan"]
tags: ["tool", "ai", "prompt", "deep-research", "law", "policy", "nature-based-solutions"]
maintained_by: "Michael Haupt"
platform: "Claude deep research, or any AI assistant with web search"
pricing: "Free to use; costs depend on the AI platform"
created: 2026-12-06
updated: 2026-12-06
source_project: "W2DF Repo"
source_documents: ["already-in-law-run-prompt.md", "already-in-law-run-2-prompt.md", "already-in-law-run-3-prompt.md", "already-in-law-run-4-prompt.md"]
epistemic_status: "documented-framework"
---

A reusable set of deep research instructions that a [[biohub|BioHub]] runs to find the law that already supports its work: every constitutional clause, statute, regulation, plan, treaty and judgment that gives [[nature-based-solutions|nature-based solutions]] and the [[frameworks/bioconomy-principles|BioConomy principles]] a right, a duty, a permission, money or standing to act.

## What it does

People working on land and water often say their country already has good environmental law, and that the trouble is nobody implements it. The scan tests that claim for one [[bioregion|bioregion]]. It lists the provisions that support nature-based work and a place-based economy, says who can use each one, and records whether anyone has found it in use.

Each provision becomes one row in a CSV register with 30 columns. A row records:

- what the provision provides, with the operative words quoted from the official text;
- what it gives people to work with (a right, a duty, a permission, money, a target or standing);
- which BioConomy principles it serves, under a strict test;
- whether it supports learning and training in nature-based work;
- what gives the instrument force, from a binding statute to a plan that only directs government;
- whether it is implemented, with the evidence and its source.

International law is included only where it binds the country or the country voted for it. Laws of other countries are listed separately, as examples for this wiki.

The register is built to be turned into one page per provision, with an Obsidian Base that sorts the rows by level, by principle and by whether the law is used.

## What you need first

Nothing beyond the names of your bioregion's country, state or province, district and municipality, and its main river or catchment. A list of the plans and by-laws your local government has adopted helps, because local instruments are the hardest for a research run to find.

## How to use it

1. Copy the instructions below into a document and fill in every [BRACKETED] field.
2. Choose the first batch in section 4. A good first batch is the constitution and the main environmental, water, biodiversity, protected-area, planning and local-government acts. Later batches can cover regulations, tax and procurement law, education and skills law, national and local plans, international law and judgments.
3. Start a Claude deep research run, or a research session in another assistant with web search, and paste the instructions.
4. **Run a verification pass on each batch.** Start a second run with the batch's rows and ask it to check every row marked `TBV` against the official text: commencement dates, quoted wording, section numbers and how the country is bound by each treaty. In the first use, this pass found material errors in about a quarter of the rows it checked.
5. For the next batch, list the ids already in the register and the facts already confirmed in section 4. This stops the run repeating work.
6. Publish the register where your bioregion's records live, such as a BioHub page in the [BioHubs directory](https://biohubs.bioconomy.earth), and send general findings, including laws from other countries and principles that proved too broad, back to this wiki.

## The instructions

````markdown
# Already in Law: a legal scan for your bioregion

Replace every [BRACKETED] field before you start. Run the scan in batches of 20 to 40
provisions, changing section 4 each time.

---

You are building a register of the law that already supports nature-based work and a
place-based economy in [BIOREGION NAME], [COUNTRY]. The bioregion lies in
[STATE OR PROVINCE], [DISTRICT OR COUNTY] and [MUNICIPALITY OR MUNICIPALITIES]. Its main
catchment is [RIVER OR CATCHMENT].

Read this whole brief before you start searching.

## 1. Why this register exists

People often say their country already has good environmental law and the problem is
that nobody implements it. This register tests that. For each provision it records what
the law provides, who can use it, and whether anyone has found it in use. A provision
that exists on paper and is never enforced is a finding. So is a claim of failure that
the record does not support.

[OPTIONAL: Add a specific claim to test, for example "Residents say the water department
never enforces licence conditions." The register will report the evidence for and
against it with equal weight.]

## 2. What the register supports

1. **Nature-based solutions.** Use the definition in UN Environment Assembly resolution
   5/5 (2022): actions to protect, conserve, restore, sustainably use and manage
   ecosystems that address social, economic and environmental challenges while providing
   benefits for people and biodiversity. In this bioregion that means
   [LOCAL EXAMPLES: e.g. wetland restoration, invasive plant clearing, fire management].
2. **The BioConomy principles**, ten working principles for an economy that keeps value
   in the place that produces it, explained at
   https://wiki.bioconomy.earth/frameworks/bioconomy-principles. Use these slugs:
   `trust`, `water-retention`, `place-retention`, `commons`, `cooperative`,
   `outcome-finance`, `regeneration-skills`, `participation`, `indigenous-knowledge`,
   `bioregional-planning`, or `other`.
3. **Learning and training** in nature-based work, recorded in the `learning_support`
   column. [OPTIONAL: name a local initiative this serves, e.g. a school, a training
   programme or a land trust.]

**The test.** Tag a principle only when the provision creates at least one of these:
a right someone can claim, a duty someone must perform, a permission someone can use,
money (a payment, grant or tax incentive), or standing to take a matter to a court or
authority. A text that only mentions the environment does not qualify.

## 3. Scope

**Levels:** International, Continental, Regional, National, State or provincial,
District or county, Municipal.

**International instruments** qualify only when [COUNTRY] has ratified, acceded to or
signed them, or voted for or formally adopted them, or when they officially interpret a
treaty [COUNTRY] is party to (a UN treaty body's General Comment, an advisory opinion of
the International Court of Justice, a regional human rights commission's decision).
Record how [COUNTRY] is bound, with the date and the depositary source.

**Laws of other countries are out of scope.** Note any strong examples in the run notes
for a separate list.

**Kinds of instrument:** the constitution, acts, regulations, by-laws, policies,
strategies and plans (including drafts gazetted for comment), treaties, resolutions,
official interpretations, and court judgments that interpret or enforce a provision or
show the state failing to implement one.

## 4. What to research in this batch

[LIST THE INSTRUMENTS FOR THIS BATCH.]

Already in the register, do not repeat: [LIST EXISTING IDS, or "none" for the first run].

Facts already established, which you may rely on: [LIST CONFIRMED FACTS FROM EARLIER
RUNS, with sources.]

## 5. What to record

One row per provision that does work for any of the purposes in section 2. Group
subsections that work together; split them when they give different people different
things. Each judgment gets its own row.

Columns, in this order:

`id`, `instrument_title`, `provision`, `provision_heading`, `citation`, `level`,
`instrument`, `subject`, `status`, `status_detail`, `in_force`, `administered_by`,
`what_it_provides`, `key_text`, `hook`, `who_can_use_it`, `learning_support`,
`learning_how`, `bioconomy_principles`, `bioconomy_how`, `local_relevance`,
`implementation`, `implementation_evidence`, `related_ids`, `local_page`, `evidence`,
`official_text`, `sources`, `last_checked`, `notes`

| Column | Allowed values or rule |
|---|---|
| `id` | Level code, instrument code and provision, e.g. `[CC]-CON-s24`, `INT-CBD-a8j`. Unique, never reused. |
| `level` | `International`, `Continental`, `Regional`, `National`, `State or provincial`, `District or county`, `Municipal` |
| `instrument` | `Constitution`, `Act`, `Regulations`, `By-law`, `Policy`, `Plan`, `Treaty`, `Resolution`, `Interpretation`, `Judgment` |
| `subject` | One of `Rights`, `Land and tenure`, `Planning and building`, `Local government`, `Water`, `Environment`, `Heritage`, `Fire and safety`, `Business and tourism`, `Organisations`, `Education`, `Climate`, `Finance` |
| `status` | `In force`, `Ratified`, `Signed`, `Adopted`, `Draft`, `Partly in force`, `Not yet in force` |
| `hook` | One or more of `Right`, `Duty on the state`, `Duty on landowners`, `Permission`, `Funding`, `Tax incentive`, `Participation`, `Planning requirement`, `Standing to act`, `Enforcement`, `Target` |
| `learning_support` | `Direct` (provides for or requires learning or training in nature-based work), `Indirect` (creates demand, money or a mandate such training could serve), `None` |
| `implementation` | `Implemented`, `Partly implemented`, `Not implemented`, `Unknown` |
| `evidence` | `IC` (confirmed in the official text or by two independent sources), `MS` (only the body that made or promotes it says so), `TBV` (not yet confirmed) |
| `local_page` | `candidate` if it governs something people in the bioregion run into (a permission, licence, registration, duty or right); otherwise blank |

- **`what_it_provides`**: a paraphrase of 40 words or fewer.
- **`key_text`**: the operative words quoted exactly from the official text, 60 words at
  most. Quote only official texts, never commentary.
- **`implementation_evidence`**: one or two sentences, each ending with a short source
  name and year. Prefer evidence from [STATE OR PROVINCE], [MUNICIPALITY] or
  [RIVER OR CATCHMENT]: audit reports, compliance and enforcement reports, parliamentary
  or council records, agency annual reports, court judgments, peer-reviewed studies. Use
  `Unknown` only when nothing was found, and say so.
- **`notes`**: start with "Force:" and say what gives the instrument force. Name the
  section that binds whom for a statute. For a plan, say whether a statute makes it
  binding, or whether it only directs government. Then record amendments, conflicts
  between sources, and anything still open.
- **`outcome-finance`**: when you tag it, say in `notes` whether the provision pays for
  verified outcomes, offers a tax incentive or pays compensation. Only the first fully
  matches the principle.

## 6. Standards for evidence

- Read the official text for every legislative row: the government gazette, an official
  legal information institute, the treaty depositary or secretariat, or the body's own
  published copy. A law firm's summary or a news report is a lead, never the source.
- Confirm that each instrument is in force on today's date, and record amendments since
  2020.
- Where sources conflict, give both in `notes` and say which you trust and why.
- If you cannot find something, say so. "No bioregional plan has been published for this
  catchment" is a finding.
- Use plain ASCII in every URL: `https://`, ordinary dots and ordinary colons. Check every
  URL character by character before you hand back.
- Describe what departments and officials have done only through named sources. Name
  officials only by public role.
- Paraphrase commentary and reports in your own words.

## 7. Deliverables

1. **The rows**, in one fenced `csv` code block with the header row: UTF-8, every field
   in double quotes, internal double quotes doubled, no line breaks inside a field. Sort
   by level in the order above, then by instrument title, then by provision.
2. **Run notes**, short:
   - *Method*: what you searched and how you decided what qualified.
   - *Counts*: rows by level, `learning_support`, principle and `implementation`.
   - *The strongest hooks*: the ten provisions that do most for nature-based work and
     the BioConomy principles, one line each.
   - *The implementation claim* (if section 1 names one): what the evidence shows.
   - *Excluded*: instruments considered and left out, with reasons.
   - *Laws elsewhere*: strong examples from other countries, one line each.
   - *Principles*: every `other` case, and any principle that proved too broad or too
     narrow.
   - *Gaps*: what you could not find, and which office could answer it.

## 8. Voice

Write in plain [BRITISH / AMERICAN] English, with metric units and [CURRENCY]. State
findings with commitment. Where the evidence is thin, say so and stop. Avoid em dashes,
"not X, but Y" constructions, three-part rhythmic lists and stock phrases.

## 9. Self-check before you hand back

- No id repeats one already in the register or another new row.
- Controlled columns use only the listed values.
- Every legislative row was checked against its official text, and `official_text`
  links to it.
- Every international row records how [COUNTRY] is bound, with a date.
- Every `notes` field starts with "Force:".
- Every `related_ids` value exists.
- Every URL is plain ASCII.
- Every row has the same number of fields.
````

## Design notes

The scan records one row per provision. A register of whole Acts says only that a law exists; a provision gives a reader the clause to cite in a letter, an objection or a funding proposal.

The test for tagging a principle (a right, a duty, a permission, money or standing) keeps the register from filling up with preambles and policy statements that sound supportive and oblige no one. It is the same test the [[frameworks/bioconomy-principles|BioConomy Principles]] page sets out.

The "Force:" note was added after the first use, when national and district plans entered the register. Plans range from frameworks a statute makes binding on every land-use decision to documents that only guide departments. Without the note, a reader cannot tell a planning duty from an aspiration.

The rule on international law (only what binds the country or what it voted for) keeps the register usable in a local hearing. A clause from a treaty the country never signed carries no weight there, however apt.

Implementation evidence is required for every row because the scan exists to test the claim that good law goes unused. The answer in the first use was mixed: most provisions were partly implemented, several Acts had been passed and never brought into force, and the specific claim of failure that prompted the scan was supported only in part.

## Limitations

AI research runs misquote statutes, confuse signature with ratification, and give a treaty's general entry-into-force date in place of the date it bound the country. The verification pass in *How to use it* is part of the method. Skipping it is not advised.

Local instruments are the hardest to find. Many municipal by-laws and plans are published only as scanned PDFs, or appear in a provincial gazette with no adoption notice online. The register will under-count them unless someone who knows the municipality supplies the list.

The scan reads the law as written and the evidence of its use. It gives no legal advice. Every row should be read against its official text before anyone relies on it.

The BioConomy principles are a working set. The first use found `outcome-finance` too broad, because it gathered tax incentives and compensation with true payments for outcomes. The instructions ask each run to say which kind it found.

## Worked example

The first use built *Already in Law* for the Valley of Grace (Genadendal and Greyton, Theewaterskloof Municipality, Western Cape, South Africa) in December 2026. Four research runs, each followed by a verification pass, produced 115 provisions from international treaties to the municipality's own plans. The register, with one page per provision, is on the [Ward 2 Development Forum register](https://df.valleyofgrace.co.za/rules/already-in-law/). Its foreign-law notes led to this wiki's page on [[concepts/rights-of-nature-in-ecuador|Rights of Nature in Ecuador]].

## Related pages

- [[frameworks/bioconomy-principles|The BioConomy Principles]]
- [[tools/ai/tax-to-commons-policy-scan|Tax-to-Commons Policy Scan]]
- [[tools/ai/catchment-dam-and-initiative-scan|Catchment Dam and Initiative Scan]]
- [[concepts/rights-of-nature-in-ecuador|Rights of Nature in Ecuador]]
- [[concepts/tax-to-commons-pathways|Tax-to-Commons Pathways]]
- [[tools/ai/index|AI Tools]]

## Provenance

Written on 6 December 2026 from the four Already in Law run prompts in the W2DF Repo project (3 to 5 December 2026), generalised for any bioregion. The Valley of Grace specifics were removed: place names, the existing register's ids, and the School of Specialisation, which became the optional learning field in section 2. The columns that named the W2DF site and the school were renamed (`local_page`, `learning_support`, `learning_how`, `local_relevance`, `status_detail`). The verification-pass step and the share of rows it corrected come from the verification reports for the first run's 38 rows.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "@id": "https://wiki.bioconomy.earth/tools/ai/already-in-law-scan/",
  "name": "Already in Law Scan",
  "description": "Reusable deep research instructions that build a register of the law already supporting nature-based solutions and the BioConomy principles in a bioregion, one row per provision, with evidence of whether each is used.",
  "applicationCategory": "AI Tool",
  "operatingSystem": "Any AI assistant with web search",
  "author": {
    "@type": "Person",
    "name": "Michael Haupt"
  },
  "datePublished": "2026-12-06",
  "isPartOf": {
    "@id": "https://wiki.bioconomy.earth/#website"
  },
  "keywords": [
    "tool",
    "ai",
    "prompt",
    "deep-research",
    "law",
    "policy",
    "nature-based-solutions",
    "bioregional-planning"
  ]
}
</script>
