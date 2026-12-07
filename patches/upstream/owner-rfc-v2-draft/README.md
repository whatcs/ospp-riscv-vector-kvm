# RFC PATCH v2 latest-mainline review candidate

Generated and validated on 2026-12-02; reviewer-facing cover and index refreshed
on 2026-12-07. This is a review candidate, not an authorization to send email.

- Base: Torvalds `19cc08c1a6a650f8e54c0461ff198be6448f425d`
- Source branch: `ospp-rfc-vector-owner-v2-latest`
- Commits: `c602c25c7`, `ce374035c`, `db7f85ab4`
- Public numbering: the already posted unversioned RFC counts as v1, so the
  next public revision is `[RFC PATCH v2 ...]`.

The prior C1 no-Vector build fix is already present in this base and is not a
prerequisite in this candidate. Builds, selftests, nested KVM/RVV, trace
evidence and the controlled fast-path A/B comparison are summarized in the
cover letter and in `docs/28-RFC-v2最新主线迁移与验证.md`.

Before any public send, incorporate human design feedback, refresh the base if
needed, rerun `scripts/get_maintainer.pl`, perform the final human/DCO review,
and regenerate mail staging. No send scripts are included here.

## Known checkpatch policy output

- The required non-standard `Assisted-by: YuanSheng: deepseek-v4-pro` trailer
  produces one non-standard-signature warning and one invalid-email error per
  patch. This policy conflict must be resolved before a public send.
- Patch 2 has nine strict formatting checks from the local `TRACE_EVENT` macro
  layout; patch 3 has the generic new-file MAINTAINERS reminder.
- `git diff --check` passes; no additional source error is hidden by these
  documented exceptions.
