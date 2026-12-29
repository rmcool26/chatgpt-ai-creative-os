# Governance and Maintenance

**Status:** Stage 5 working policy  
**Maintainer:** rm cool 26 (repository maintainer: [rmcool26](https://github.com/rmcool26))

## 1. Ownership and decisions
- The repository maintainer owns the canonical repository, release decisions, and approval of changes to universal operating rules.
- Contributors may propose changes through GitHub issues or pull requests.
- A proposed change is not an approved OS rule until it is reviewed and merged by an authorised maintainer.
- Project-specific decisions remain with the relevant project owner and must not silently become universal policy.

## 2. Contributions and feedback
Use the repository's GitHub Issues to report a defect, unclear instruction, missing workflow, or improvement. Include:
- The file and section affected.
- What happened or what is unclear.
- The expected behaviour or proposed change.
- A minimal reproducible example where practical, with confidential details removed.

Use a pull request for a concrete change. Explain the reason, affected modules, compatibility implications, and checks performed. Do not submit confidential client assets, personal data, credentials, private prompts, or proprietary material.

## 3. Change control
Classify changes before merging:
- **Universal rule:** affects all projects or environments; requires maintainer review for conflicts, safety, privacy, approval boundaries, and impact on existing workflows.
- **Specialist workflow:** affects a discipline or project family; review routing, deliverables, acceptance criteria, and links.
- **Adapter:** environment-specific; must not weaken universal rules and must state actual tool limitations.
- **Template/documentation:** check clarity, completeness, and compatibility with the workflow.

For material changes:
1. Inspect current canonical files and approved architecture decisions.
2. Identify affected modules and downstream references.
3. Make the smallest coherent change.
4. Run link, index, terminology, and instruction-consistency checks.
5. Update the changelog and summary when the change affects current status or decisions.
6. Re-fetch changed files and verify their contents and commit results.

## 4. Versioning and deprecation
- Use semantic versioning where practical: patch for corrections, minor for backward-compatible capabilities or workflows, major for breaking changes to the operating contract or file structure.
- Record user-visible changes in CHANGELOG.md.
- Mark superseded guidance as deprecated, link to its replacement, and state when it should no longer be used.
- Remove deprecated material only after checking inbound links and migration needs.
- Keep adapters compatible with the current universal contract; document any environment-specific differences.

## 5. Evidence, privacy, and licensing
- Do not publish client-confidential information, personal data, credentials, access tokens, private source material, or identifiable user research without explicit permission and an appropriate legal basis.
- Prefer anonymised, synthetic, or public-domain examples in the community repository.
- Obtain rights or permission for third-party text, images, fonts, code, datasets, and other assets before redistributing them.
- Cite external sources where required and preserve applicable licence notices.
- Do not store raw project research or test evidence in this public repository unless it is authorised, necessary, and appropriately sanitised.
- Record what was actually checked. Never fabricate user feedback, test results, source verification, or tool capability.

## 6. Regression checks before release
At minimum:
- Verify all relative Markdown links and referenced file paths.
- Check OS-INDEX coverage and repository structure.
- Check version and stage status across README, summary, changelog, validation and release documents.
- Review activation instructions against the current repository and available environment capabilities.
- Check that approval, privacy, security, evidence, and external-action boundaries remain intact.
- Re-fetch every changed file and verify the committed content.
- Record unresolved issues and known limitations in the release-readiness document.

## 7. Feedback and support expectations
This is a reusable framework, not a promise of support for every AI model, connector, tool, or project type. Users should verify access and capabilities in their own environment. Report reproducible issues through GitHub Issues; avoid sharing secrets or confidential project information in public reports.
