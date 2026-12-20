# Changelog

- 2026-10-15 — Public release: bot, builder, 80 original SAP-C03 new-topic questions (two banks), architecture diagram.
- 2026-10-15 — `build_csv.py` also parses local `sources/*.docx` sample-question files (private, not shipped).
- 2026-10-15 — Study cards: `build_notes.py` turns a slide-deck PDF into `data/study_notes.csv` (private); the bot posts a random slide topic every `STUDY_EVERY_MIN` minutes (Claude note + redrawn diagram + "Quiz me on this" button to the closest bank question); `/study` command.
- 2026-10-16 — online sources parsed from sources/online/ (open-exam-prep 100, certsafari 35, PatrickWiloak 40, certland 8, blogs): bank 449 → 653.
- 2026-12-03 — Telegram network errors are logged as one warning line instead of a full traceback (`on_error` in `bot.py`); every other error keeps its traceback.
- 2026-12-03 — Official SAP-C03 domain weights (exam guide now public): 25 / 25 / 15 / 15 / 20 instead of the provisional 20 each, so the predicted score follows the real blueprint; coach prompt updated to match.
- 2026-12-20 — 30 original questions for skills the published SAP-C03 exam guide added that the bank did not cover (IPv6 and dual-stack, EKS Hybrid Nodes and EKS/ECS Anywhere, Lambda durable functions and tenant isolation, IAM Roles Anywhere, EKS Pod Identity, AgentCore Identity, threat modelling, data residency, generative AI cost, multi-Region container DR, AWS Transform, Bedrock Evaluations, model drift, RUM, Container Insights, controlled remediation, artifact signing): `banks/2026-12-20-claude-sap-c03-guide-gaps.md`. Each key was checked against AWS docs and by a blind solver. Bank 651 → 681.
