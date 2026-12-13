# Inquiry Classifier (n8n) – keyword MVP

Routes incoming customer inquiries for an education, career and relocation
consultancy into **Education**, **Career**, **Relocation** or **Other**,
and drafts a personalised first reply for each.

![Workflow](workflow.png)

## How it works
1. **Sample inquiries:** a Code node generates synthetic customer messages
2. **Route by topic:** a Switch node matches keywords with regex
3. **Tag + reply draft:** each branch adds a `segment` field and a reply draft
4. **Combine:** a Merge node collects all results in one table

## Results
| Version | Method | Accuracy (15-message test set) |
|---|---|---|
| v1.1 | Keyword rules (regex) | 33% (5/15) |

Main failure types: missing vocabulary (8), false positive on short words (1), rule order on multi-topic messages (1).
Turkish morphology makes keyword matching especially brittle (e.g. "çalışabilir" does not match "iş").

## What I learned
- Switch sends an item to the **first** matching rule, so a message like
  "Can I find a job after university?" lands in Education only.
- Keyword rules are brittle (e.g. short words matching inside other words).

## Next version
- Replace keyword rules with an LLM classifier (primary + secondary topic)
- Write results to Google Sheets as a lightweight CRM
- Add a human-approval step before any reply is sent

## How to run
Import `inquiry-classifier.json` into n8n (self-hosted or cloud) and
click **Execute workflow**. No credentials needed. All data is synthetic.
