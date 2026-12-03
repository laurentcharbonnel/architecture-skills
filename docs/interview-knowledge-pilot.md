# Technical interviews and private knowledge in Claude Code

This is a manual pilot. The prompts below work without installing new skills. Indexing and automatic handoffs are proposed, not implemented.

## Set up once

Keep separate checkouts on an approved work device. Use a private working directory outside the project for discovery. Grant access only to sources permitted for this Claude Code session.

| Location | Contents and ownership |
| --- | --- |
| Shared ADR checkout | Team decisions. Read only during discovery. |
| Private knowledge checkout | Product IDs and aliases, capabilities, validated mappings, meeting references and optional interview notes. Keep originals in their authorized location. |
| Each project checkout | Project design, contracts and proposed decisions, reviewed through project PRs. |
| Local cache outside Git | Two disposable search indexes. Never publish either or synchronize the private workspace to a shared location. |

Check installed work skills first. If an interview skill can stop without generating an ADR, reuse it. Otherwise paste the discovery prompt. Keep the existing meeting ingestion and product-name checks. Do not copy work skills or data into this public repository.

## Discover without committing to a deliverable

> Help me explore this topic one question at a time. Ask what I need to understand. Search relevant authorized sources as the problem becomes clearer. Separate evidence, assumptions, proposals and open questions. Clarify whether each constraint is a product limitation or a project choice. At a pause, summarize in chat. Offer to stop, save a private checkpoint, prepare a brief, start a design or draft an ADR. Offer private knowledge review independently of that choice. Write nothing until I choose.

For a private checkpoint, save the goal, answers with stable question IDs, source references, unresolved questions and next question. For a design handoff, pass only approved context to `architecture-design`. Use New Design for a concept or Existing Design for documented architecture. Reuse resolved answers and resume from the project's `interview/state.md` when present. Check approved enterprise standards separately. A prior ADR applies only within its verified scope.

Use `lucid-to-brief` for diagram input, `architecture-to-lucid` for requested views and `implementation-planning` after design validation. Draft an ADR only on request. Team adoption follows the existing review process.

## Review reusable findings

Use this prompt after meeting ingestion, discovery or a design checkpoint. If the pilot works, package it privately as `knowledge-update`.

> Compare new findings with existing private entries. Show only proposed changes, each with target ID, exact before/after, scope, evidence status and a dated source locator. Flag conflicts, aliases and unknown products. Ask me to approve, defer or discard each edit. Apply only approved edits to the private base. Recheck the target before writing. Skip duplicates and ask again if it changed. Never change shared ADRs or project files in this step.

Use a transcript timestamp or a saved private question ID. For an unsaved interview, request permission to retain a minimal dated excerpt with the approved edit. Defer unsupported claims. Approval to record a request does not establish a capability. Keep links from private products to shared ADRs in the private base only.

Prepare any shared PR in a separate session with access limited to shared sources and explicitly cleared inputs. Check the diff for private names, paths and excerpts.

## Search and refresh

For the first trial, search selected files by keyword and product alias and open the relevant passages. If search volume warrants it, build two local full-text indexes behind one search command.

- Store source ID, title, locator, revision and searchable text. Include decision, status, scope and replacement links for ADRs. Include product and capability IDs, evidence status and passage references for private entries.
- Build once. After syncing shared changes or approving private edits, compare file hashes, update changed entries and remove deleted or inaccessible sources. Flag private links for review when their ADR changes.
- Query by product or capability and separately by problem keywords to find cross-cutting decisions. Return a short ranked list with provenance. Verify status, revision and scope in the originals. Report missing or stale coverage. Never load the entire index into the interview.

## Trial with fictional data

1. In a meeting, someone requests batch export. Record a need. Verify the product-to-capability mapping stays unchanged.
2. In an interview, establish that the current service supports batch export but the pilot will export one item at a time. Verify the service claim against documentation. Approve only the capability update. Keep the pilot constraint in the project.
3. Repeat the review. Expect no duplicate edit. Stop discovery without requesting an ADR. Expect no ADR file.
4. Start a second project. Check that search retrieves the capability and a relevant shared decision, with sources. Confirm the first project's constraint is not treated as a general rule and the shared diff contains no private material.
