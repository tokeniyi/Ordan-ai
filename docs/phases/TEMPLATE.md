# Starting documentation for a phase

Use the paired-document structure described in [DOCUMENTATION-STANDARD.md](DOCUMENTATION-STANDARD.md).

For a new phase, create:

- `phase-NN-short-name/implementation.md` from [IMPLEMENTATION-TEMPLATE.md](IMPLEMENTATION-TEMPLATE.md).
- `phase-NN-short-name/future-improvements.md` from [FUTURE-IMPROVEMENTS-TEMPLATE.md](FUTURE-IMPROVEMENTS-TEMPLATE.md).

The implementation document starts as a plan and becomes the implementation record after the feature ships. The future-improvements document tracks justified post-V1 evolution.

For historical phases that already have a useful flat write-up, keep it. Add a retrospective review under `docs/improvement-reviews/` and link it from the central index instead of rewriting the original account unnecessarily.
