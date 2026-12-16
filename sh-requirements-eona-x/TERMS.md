# EONA-X Semantic Hub requirements

EONA-X requirements for the Semantic Hub (REQ-101 to REQ-123, and REQ-103-1 to REQ-103-8), authored by EONA-X (eona-x/backlog#1535).

- Each requirement is a `cccev:Requirement` (SEMIC CCCEV 2.1.0) in an `oslc_rm:RequirementCollection` (OSLC RM 2.1), and `oslc_rm:elaborates` the generic Semantic Hub requirements it builds on.
- The generic requirements, the profile terms (`shreq:normativeLevel`, `shreq:requiresAssetType`, and the category, normative-level and asset-type schemes) and the SHACL shapes live in the Semantic Hub requirements repository, under the placeholder namespace `https://w3id.org/semantic-hub/` until the community namespace is decided (eona-x/backlog#1534).
- Validation: `vocabulary-check` runs here. The requirement shapes run from a clone of the requirements repository with `python -I tools/shapes_check.py external <path to this ontology.ttl>`.
- Status uses the EU concept-status table; every requirement here starts as DRAFT.
