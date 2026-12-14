# Inquiry Classifier (n8n)

An n8n automation for an education, career and relocation consultancy:
it collects customer inquiries, classifies them by topic, drafts a first reply
and stores everything in a lightweight CRM. Built step by step, with each
version measured against the previous one.

## v2 – Real intake + lightweight CRM
![Form](v2-form.png)
![Workflow v2](v2-workflow.png)

1. **n8n Form** collects name, email, country, message and a GDPR consent checkbox (all fields required)
2. **Normalize** trims text and lowercases emails
3. **Validate** flags messages shorter than 10 characters as `invalid` (not classified)
4. **Route by topic** uses keyword rules (regex) → Education, Career, Relocation or Other
5. **Save to CRM** writes every inquiry to an n8n Data Table with `segment`, `reply_draft` and `status`

![CRM table](v2-table.png)

## v1 – Keyword MVP
![Workflow v1](workflow.png)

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
- Validating and normalizing input early keeps the CRM clean.
- Test data should be synthetic (`example.com`) before anything is shared publicly.

## Roadmap
- [x] v1 – Keyword routing + reply drafts
- [x] v1.1 – Fixed test set + automatic accuracy check (baseline 33%)
- [x] v2 – Form intake, validation, Data Table CRM
- [ ] v3 – LLM classifier (primary + secondary topic, urgency) measured on the same test set
- [ ] v4 – LLM reply drafts with guardrails + human approval before sending
- [ ] v5 – Error handling, retries, fallback to keyword rules, duplicate check
- [ ] v6 – Weekly summary report

## How to run
- **v1 / v1.1:** import `inquiry-classifier.json` or `inquiry-classifier-v1.1.json` into n8n
  and click **Execute workflow**. No credentials needed.
- **v2:** import `inquiry-intake-v2.json`, create a Data Table named `inquiries` with the columns
  `name, email, country, message, segment, reply_draft, status`, select it in the
  **Save to CRM** node, then open the form via the Form Trigger's test URL.

All data in this repository is synthetic.
