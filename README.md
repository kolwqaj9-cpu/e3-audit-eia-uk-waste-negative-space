# Statutory Permit-to-Enforcement Set Difference (E \ P) in U.K. Regulated Waste Operations: Corporate Audit & Duty-of-Care Supplement

Objective name-normalised set difference between U.K. waste permit holders (P: 9,570 permits, 5,625 normalised holders) and U.K. enforcement action subjects (E: 7,696 actions, 4,446 distinct subjects): 6,099 actions (0.792 of actions) and 4,015 distinct subjects fall outside the valid permit set (E \ P). Contains public sector information licensed under the Open Government Licence v3.0. Point-in-time snapshot 2027-01-01T03:20:00Z.

Snapshot: `snapshot_ts_utc = 2027-01-01T03:20:00Z`. SKU: `DD-AUD-6D-E3-149`.

## Quick start
1. Open `blind_screen.html` in any browser (no network requests; CSP default-src 'none').
2. Paste one identifier per line and click the local button.
3. Cite the dataset with `CITATION.cff` and the style-specific citation file `CITATION_APA.txt`.

## Files
- `blind_screen.html` — zero-upload OMGBLM57 v2 blind screen (English UI)
- `sample_output.ndjson` — 5 objective hash sample rows
- `CITATION_APA.txt` + `CITATION.cff` — citation metadata
- `DATASET_CARD.md`, `NOTICE`, `LICENSE`, `llms.txt`, `MANIFEST_SHA256.txt`

## Objective facts
- waste_operation_permits = 9570; distinct_permit_numbers = 9570
- distinct_normalised_permit_holder_names = 5625
- enforcement_actions = 7696; distinct_normalised_subjects = 4446
- E_minus_P_enforcement_actions = 6099
- E_minus_P_distinct_subjects = 4015
- E_minus_P_share_of_actions = 0.792
- hse_notices_in_snapshot = 1158
- objective_definition: normalised(offender) NOT IN normalised(permit_holder_names) — exact name-normalised set difference E \ P
- scope: corporate/organisational names only; no natural-person identifiers; Non-FCRA

## Scope
Corporate/organisational names only; no natural-person identifiers; Non-FCRA; exact set difference on normalised public register names only; name variants may create differences and outputs are not liability findings. Contains public sector information licensed under the Open Government Licence v3.0 (https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
