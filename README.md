# Responsible AI at Evidencegrid

How the AI in Evidencegrid is designed: what it does, what it does not do and the rules we follow.

> **Stage.** Evidencegrid is in development. The current stage is the MVP, and we are inviting research groups to early access. This document describes the product we are building. The measures we plan to publish do not exist yet.

## What the AI does
- Helps frame the question as PICO, sets inclusion and exclusion criteria and drafts a protocol for registration.
- Writes search queries for each database, collects candidate records and removes duplicates.
- Screens titles, abstracts and full texts, with several agents judging each paper independently.
- Extracts data twice and rates risk of bias with tools such as RoB 2.
- Compares each paper with its trial registry entry and flags discrepancies.
- Runs the meta-analysis in statistical code, rates certainty with GRADE and writes a PRISMA 2020 report.
- Checks every number in the report against its source and watches for new studies.

## What the AI does not do
- It is not a medical device and gives no advice about individual patients.
- It does not sign a review. A review is finished only when a named person signs it.
- It does not settle disagreements between agents or flagged discrepancies on its own. A person does.
- It does not conclude that anyone acted in bad faith when a paper and its registry differ.
- It does not calculate statistics inside the language model.
- It does not mass download full texts against publisher terms, and reports do not reproduce long passages from articles.

## Who decides
People do, at every key step:

| Step | The person's decision |
| --- | --- |
| Question and protocol | Approves the question, the criteria and the protocol before any search runs. |
| Search | Can review and adjust the search strategy. |
| Screening | Decides when agents disagree. |
| Extraction and appraisal | Checks every flagged discrepancy. |
| Analysis | Reviews the analysis choices and certainty ratings. |
| Report and updates | A named person signs the review and decides on each update. |

## Data and consent
- Full texts come from open access sources such as PubMed Central and preprints, the client's own institutional subscriptions and publisher licences. We check that a licence allows AI processing.
- Data and facts are extracted. Reports are written in our own words.
- The website uses no cookies, analytics or tracking. Its forms prepare an email in your own mail app and send nothing to a server.
- When you email us, we use your details only to reply and to discuss early access or a partnership, on the basis described in the [privacy policy](https://evidencegrid.space/privacy/).

## Rules we are building for
- **PRISMA 2020** for reporting reviews.
- **RoB 2** for risk of bias.
- **GRADE** for certainty of evidence.
- **GDPR** for personal data received through the website and email.
- **Publisher licences** for the use of full texts.
- Every review is labelled as produced with AI and checked by people.

## How we will test it
We take one narrow clinical question with mostly open access literature and an existing review done by people, rebuild it from scratch, and report recall, extraction accuracy, agreement and time, including the unflattering results.

## Contact
contact@evidencegrid.space

## Licence
This document is licensed under [CC BY 4.0](LICENSE).
