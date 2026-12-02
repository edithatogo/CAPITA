# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/CAPITA` on `master`, starting from
commit `8f8e49793ed2e11386356568e3b1b7127fe336d9` and tree `c16eeaa8f689126facf4d6a25a95bc9df66c7c39`. It belongs to the
repositories-with-open-PRs cohort; no assertion that every current PR is
conflict-free is made.

This maintenance caller applies only to this fork of the Australian tax-and-transfer microsimulation model. SAS programs, policy parameters, population weights, reference outputs and upstream attribution retain their existing scope. Neither SAS nor the separately licensed ABS microdata was acquired or executed. The two new GitHub maintenance files do not provide model validation or permission to reuse underlying data.

Both central references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`. The caller grants
only `contents: read` and `pull-requests: read`, with no local checkout, steps
or inherited secrets. The shared job checks out its fixed central source
without persisted credentials, reads current metadata and may acquire bounded
public Git objects to prepare at most two isolated proposals within 12 minutes.
Repository writes, PR publication, merging, model execution and automatic
consumer acceptance remain outside that authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The three reconciliation workflow
names are excluded from self-triggering. Serial GitHub concurrency may coalesce
pending events and does not promise a separate run for every event.

## Ownership and source validation

Complete current open-PR file inventories were checked: #5 (`e6a9c89de897`), #2 (`60fa4334c0a5`). Neither new
path overlaps them. Existing workflows, native source, settings, required checks
and scientific or data controls are preserved.

Preparation used only exact root/GitHub/workflow tree metadata and the small
applicable text files. Native Git independently reconstructed every changed
ancestor's original tree identity before creating the two-file additive tree.
Unchanged subtree and blob identities are retained without acquiring their
payloads. This is a bounded source view, not a complete working checkout.

The caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1. Exact
canonical-source/caller checks retain the same 16 rejected source, permission,
execution, checkout, timeout and event-boundary negative controls. The two
prepared files passed the existing pinned Gitleaks 8.30.1 staged scanner in a
disposable source view, using the unchanged shared configuration. Repository
ignore files and inline allowances cannot waive that check. This does not
claim full-history privacy or native application-suite qualification.

The README requires separately obtained SAS software and ABS microdata for distributional modeling. No SAS, reference-case or licensed-data validation was run or claimed for this source-only addition. Open PR #2 owns the proposed CONTRIBUTING.md; it remains separate and is not represented as merged guidance. The existing privacy workflow and applicable proposed-head requirements remain required.

## Integration and rollback

- [x] Prepare the scoped source change and exact tree/file evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream contribution, local-computer
installation, runtime migration, data release or additional authority is implied.

## Applicable source context

- [README.md](https://github.com/edithatogo/CAPITA/blob/8f8e49793ed2e11386356568e3b1b7127fe336d9/README.md)
- [.github/pull_request_template.md](https://github.com/edithatogo/CAPITA/blob/8f8e49793ed2e11386356568e3b1b7127fe336d9/.github/pull_request_template.md)
- [.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/CAPITA/blob/8f8e49793ed2e11386356568e3b1b7127fe336d9/.github/workflows/privacy-secrets.yml)
