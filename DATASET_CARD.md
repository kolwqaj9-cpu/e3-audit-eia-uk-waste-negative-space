---
license: cc0-1.0
task_categories:
- tabular-classification
language:
- en
---
# Dataset Card — Statutory Permit-to-Enforcement Set Difference (E \ P) in U.K. Regulated Waste Operations: Corporate Audit & Duty-of-Care Supplement

## Summary
Objective name-normalised set difference between U.K. waste permit holders (P: 9,570 permits, 5,625 normalised holders) and U.K. enforcement action subjects (E: 7,696 actions, 4,446 distinct subjects): 6,099 actions (0.792 of actions) and 4,015 distinct subjects fall outside the valid permit set (E \ P). Contains public sector information licensed under the Open Government Licence v3.0. Point-in-time snapshot 2027-01-01T03:20:00Z.

## Snapshot
snapshot_ts_utc = 2027-01-01T03:20:00Z

## Scope and ethics
Corporate/organisational names only; no natural-person identifiers; Non-FCRA; exact set difference on normalised public register names only; name variants may create differences and outputs are not liability findings. Contains public sector information licensed under the Open Government Licence v3.0 (https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

## Objective set-difference facts
- waste_operation_permits = 9570; distinct_permit_numbers = 9570
- distinct_normalised_permit_holder_names = 5625
- enforcement_actions = 7696; distinct_normalised_subjects = 4446
- E_minus_P_enforcement_actions = 6099
- E_minus_P_distinct_subjects = 4015
- E_minus_P_share_of_actions = 0.792
- hse_notices_in_snapshot = 1158
- objective_definition: normalised(offender) NOT IN normalised(permit_holder_names) — exact name-normalised set difference E \ P
- scope: corporate/organisational names only; no natural-person identifiers; Non-FCRA

## Blind index
OMGBLM57 v2 dynamic bitmap, n_keys=15195, m_bits=262144, k=10, theoretical_fpr=0.00027137.

## Citation
Determination Data. (2027). Statutory permit-to-enforcement set difference (E \ P) in U.K. regulated waste operations: Corporate audit & duty-of-care supplement [Data set]. https://determinationdata.com/checkout/mor?sku=DD-AUD-6D-E3-149

## Delivery and contact
https://determinationdata.com/checkout/mor?sku=DD-AUD-6D-E3-149 (self-serve) — records@determinationdata.com (asynchronous written delivery; no phone, no meetings).
