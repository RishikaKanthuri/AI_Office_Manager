# Field-Service AI Office Manager Prototype

A Google Colab prototype for an AI office manager built for trade contractors (HVAC, plumbing, electrical). It processes inbound text or uploaded audio calls, checks customer records and technician availability in `America/Toronto`, drafts structured `OfficeManagerAction` tickets using Gemini (`gemini-3.5-flash-lite`) and Pydantic, and enforces deterministic Python guardrails and owner approval before execution.

---

## Key Components

- **Multimodal Intake & Retries (`handle_inbound_message`, `call_with_retry`):** Accepts text (`Phone Call` or `SMS / Text`) or audio files via `types.Part.from_bytes`, passes audio across both tool-calling and structured ticket steps, and retries transient `429` / `503` / `UNAVAILABLE` errors with exponential backoff and jitter.
- **Tool Execution Ledger (`ToolExecutionLedger`):** Runs `lookup_customer_record` and `check_tech_schedule` in Python over up to 5 turns and records actual return payloads so guardrails never rely on model prose.
- **Exact Customer Lookup (`_run_lookup_customer_record`):** Matches exact normalized full names (`"marco rossi"`, `"claire bennett"`) and returns `matched: False` on non-matches to avoid wrong-account or balance mix-ups.
- **Schedule & Date/Time Engine (`_run_check_tech_schedule`):** Normalizes trade synonyms (e.g., `"heating"` -> `"hvac"`), handles `America/Toronto` times (`08:00 AM – 06:00 PM`, Saturdays allowed, Sundays off), avoids ISO-date/time-range collisions, flags unclear/past/invalid slots without guessing, detects overlaps, and proposes verified future slots.
- **Deterministic Guardrails & Approval (`apply_approval_guardrail`, `resolve_owner_approval`):** Forces `requires_owner_approval = True` (`PENDING_OWNER_APPROVAL`) on overdue balances, unconfirmed full names, schedule conflicts/unavailable slots, unclear/past/invalid/out-of-hours times, unverified bookings, quotes/invoices/urgent requests, or `High` urgency. Executes only on exact `"approve"` or non-empty `"edit"`.

---

## Setup & Usage

1. Add `GEMINI_API_KEY` to **Colab Secrets**.
2. Install `google-genai` and `pydantic` in the first cell.
3. Run the main script cell, choose text (`Phone Call` / `SMS / Text`) or upload audio, handle owner approvals (`approve`, `edit`, or `reject`), and press **Enter** on an empty prompt to exit.

---
 
