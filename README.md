# Pharmacovigilance Task 2 — Medical Coding and Narrative Quality

**Track:** Pharmacovigilance
**Level:** Beginner-friendly
**Source dataset:** `pv-case-intake-sample.csv` (4 cases, PV-101 to PV-104)

> **Training only:** all products, people, and cases here are fictional. This is
> not medical advice and must not be used for real safety reporting.

## What this submission contains

| File | Purpose |
|---|---|
| `README.md` | Explanation, coding rules, coded table, narratives, limitations |
| `coded-cases.csv` | The coded dataset, one row per case |
| `pv-case-intake-sample.csv` | Original source file, unchanged, for comparison |

## What I did

1. Audited the source columns and identified which checklist fields had no
   corresponding source field.
2. Wrote the coding rules down **before** coding any row, so the same rule is
   applied to every case.
3. Mapped each reported event term to a single coded term, keeping any severity
   adjective separate from the term itself.
4. Wrote one chronological, fact-only narrative per case.
5. Ran a consistency pass so that the source, the coded table, and the
   narratives do not contradict each other.

## Coding rules applied

| Field | Rule | Result for this dataset |
|---|---|---|
| `case_id` | Preserve exactly; never renumber | PV-101 to PV-104 unchanged |
| `reporter_country` | Expand ISO 3166 alpha-2 code to country name | IN → India; GB → United Kingdom |
| `patient_age` | Copy integer + "years". A **blank** cell is recorded as "not documented in source" — never as "unknown" and never inferred | 34, 61, 27, not documented |
| `patient_sex` | F → Female, M → Male, U → Unknown. A coded "U" is an explicit answer, not a gap | Female, Male, Female, Unknown |
| `product` | Title case; strip strength and dosage form if present; keep brand as reported | Velunex (all 4 cases; no strength or form present) |
| `dose` / `route` / `indication` | No source field exists for these, so they are recorded as "not in source" for every case. They are **not** inferred or invented | not in source (all 4 cases) |
| `event` | Map to one coded term per concept, Title case. Strip severity adjectives from the term and store them separately | see mapping table below |
| `onset_after_use` | Copy verbatim; also record in days so cases can be ordered | 3 hours (0.125 d), 2 d, 4 d, 3 weeks (21 d) |
| `outcome` | Copy as reported | Recovered / Recovering |
| `seriousness_note` | Copy verbatim. Not re-adjudicated in this task | as supplied |
| `concomitant_information` | This column mixes concomitant answers with unrelated case notes; it is split into "concomitant" and "other notes" | see note below |

### Event term mapping (verbatim → coded term)

| Verbatim | Coded term | Reasoning |
|---|---|---|
| Nausea | **Nausea** | Already a single clean concept; no change needed |
| Loss of consciousness | **Loss of consciousness** | Kept exactly as reported. It was **not** re-mapped to Syncope: "syncope" is a distinct clinical concept that the reporter did not state. Changing it would be an inference, not a code. Flagged as a query candidate in a real system |
| Mild rash | **Rash** (severity: mild) | "Mild" is a severity qualifier, not part of the event term. It is removed from the term and preserved in a separate severity column, so no information is lost |
| Appendicitis | **Appendicitis** | Already a clean term; no change needed |

### Note on the `concomitant_information` column

The column header says "concomitant", but two of its four values do not answer
the concomitant question at all:

| Case | Value | What it actually is |
|---|---|---|
| PV-101 | None reported | Concomitant answer: there were none |
| PV-102 | Unknown | Concomitant answer: not known |
| PV-103 | No rechallenge | Unrelated case note — a rechallenge statement |
| PV-104 | Medical history incomplete | Unrelated case note — a history statement |

So PV-101 and PV-102 keep their value in the concomitant field, and the
concomitant field for PV-103 and PV-104 is recorded as "not documented", with
their text moved to "other notes".

**"None reported" and "Unknown" are deliberately kept distinct.** One is a
positive statement that no concomitant medicines were taken; the other is an
admission that this is not known. Merging them would destroy information.

## Coded cases

| case_id | country | age | sex | product | dose | route | indication | event verbatim | coded event | severity | onset | outcome | seriousness (as supplied) | concomitant | other notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PV-101 | India | 34 | Female | Velunex | not in source | not in source | not in source | Nausea | Nausea | not reported | 3 hours | Recovered | Not serious | None reported | — |
| PV-102 | India | 61 | Male | Velunex | not in source | not in source | not in source | Loss of consciousness | Loss of consciousness | not reported | 2 days | Recovering | Emergency hospital admission | Unknown | — |
| PV-103 | United Kingdom | 27 | Female | Velunex | not in source | not in source | not in source | Mild rash | Rash | mild | 4 days | Recovered | Not serious | not documented | No rechallenge |
| PV-104 | India | not documented | Unknown | Velunex | not in source | not in source | not in source | Appendicitis | Appendicitis | not reported | 3 weeks | Recovered | Hospitalisation | not documented | Medical history incomplete |

The same data is supplied as `coded-cases.csv`.

## Case narratives

Written in chronological order, past tense, third person, using only facts
present in the source file. No causal language is used, and nothing is inferred.

**PV-101**
A 34-year-old female patient in India received Velunex. Three hours after use,
nausea began. The patient recovered. The case was reported as not serious. No
concomitant medicines were reported.

**PV-102**
A 61-year-old male patient in India received Velunex. Two days after use, loss
of consciousness occurred, and the patient was admitted to hospital as an
emergency. The patient was recovering at the time of reporting. Concomitant
medicines are unknown.

**PV-103**
A 27-year-old female patient in the United Kingdom received Velunex. Four days
after use, a mild rash began. The patient recovered. No rechallenge was
performed. The case was reported as not serious.

**PV-104**
A patient of unknown age and sex in India received Velunex. Three weeks after
use, appendicitis occurred, and the patient was hospitalised. The patient
recovered. Medical history is incomplete.

## Limitations and deliberate omissions

1. **No dose, route, or indication fields exist in the source file.** These
   cannot be normalised in this exercise, and they were not inferred.
2. **PV-104 age is blank, not "unknown".** A blank cell means the dataset holds
   no value; it does not establish that the reporter failed to provide one.
   It is recorded as "not documented in source".
3. **PV-104 sex is `U`**, which is an explicit entry meaning unknown. It is
   therefore recorded as "Unknown", which is a different situation from the
   blank age field.
4. **PV-103 does not state that the product was stopped.** "No rechallenge was
   performed" only states that the product was not re-started. A
   discontinuation has not been recorded, so none was written.
5. **Seriousness was not re-adjudicated.** The source value is transcribed
   verbatim; seriousness criteria, severity grading, expectedness, and
   causality assessment are outside the scope of this task.
6. **"Loss of consciousness" was not re-coded to Syncope** because the reporter
   did not state syncope. In a live system this would be raised as a query.

## Consistency check (source ↔ table ↔ narrative)

| Check | Result |
|---|---|
| Every claim in each narrative is traceable to a source cell | Pass |
| Every coded term traces back to a verbatim source term | Pass |
| Same verbatim always produces the same coded term | Pass (each verbatim appears once) |
| Severity adjectives removed from terms and preserved separately | Pass (PV-103) |
| "None reported" not merged with "Unknown" | Pass |
| Blank age not reported as "unknown" or inferred | Pass (PV-104) |
| No dose, route, or indication invented | Pass |
| No causal language ("due to", "caused by", "related to") in narratives | Pass |
| No discontinuation, history, or test result added beyond the source | Pass |
