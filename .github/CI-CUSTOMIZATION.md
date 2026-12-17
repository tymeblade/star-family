# CI customization guide for maintainers and AI assistants

This guide applies to the onboarding workflow in this pull request. It documents what the starter is known to do; it is not evidence that the repository build, tests, security controls, or deployments are complete. Verify repository-specific behavior in this repository before changing CI.

## Verified starter behavior

- The caller runs for pull requests, pushes to main, and manual workflow dispatch.
- This onboarding revision calls tymeblade/github-ci-templates reusable-ci.yml at v1.0.0. If that reference changes, inspect the exact referenced file and version before relying on this description.
- The reusable workflow checks out the repository, can configure a supported runtime, and can execute optional setup, dependency-install, build, and validation commands.
- It invokes git diff --check and then the configured validation command. git diff --check on its own does not prove that the entire pull-request patch was checked, and it is not a test, build, lint, or domain-specific validation.
- The reusable workflow requests contents: read only. It does not request or pass secrets, deploy, publish artifacts, modify repository contents, or configure branch protection.
- A passing starter run proves only that the configured commands exited successfully. It does not prove CI is comprehensive or that the application is correct.

## How to customize

Edit the inputs under jobs.ci.with in .github/workflows/ci.yml:

- runtime: none, python, node, go, dotnet, java, or custom. Choose based on actual manifests and project documentation.
- runtime-version: required when selecting a named runtime. Use a version supported by repository evidence; do not guess.
- setup-command: optional setup command; required for custom runtime.
- install-command: optional dependency installation. Prefer the existing lockfile and documented package manager.
- build-command: optional build or compile command supported by this project.
- validation-command: required. Set a real, repeatable test, lint, schema, documentation, or other relevant validation command. Do not leave whitespace checking as the only meaningful validation unless the repository owner confirms no stronger check is applicable.

Use the smallest relevant command set. For specification-only or documentation repositories, do not add an unrelated programming runtime; identify and use a real applicable validator if one exists.

## Instructions for AI assistants

Before editing, read this guide and the current workflow. Inspect manifests, lockfiles, scripts, tests, and setup documentation. Use those files as evidence. State which facts are observed and which changes are recommendations. Cite the file or existing command that supports repository-specific choices.

If the repository does not establish a safe command or version, do not hallucinate one. Leave it unchanged and ask the maintainer, or clearly state the uncertainty in the pull request. Never claim CI is comprehensive, secure, passing, or production-ready without direct evidence. Report which checks actually ran and which could not be verified.

## What you may do

You may select a supported runtime and documented version, add project-owned setup/install/build/test commands, and propose extra checks after reviewing their permissions, triggers, effects, and maintenance cost. You may update the shared workflow reference after reviewing the exact release and compatibility.

## What you may not assume this template does

The template does not deploy, release, publish packages, create secrets or tokens, configure environments, set branch protections, require status checks, enable CodeQL, or enable dependency or secret scanning. These features need a separate, reviewed, repository-specific design. A green run is not proof that any of these capabilities exist.

## Must always do

- Keep token permissions least-privilege. Explain any requested permission in the pull request.
- Derive runtime versions and commands from repository evidence.
- Treat every CI shell command and action as executable code; review it before use.
- Keep secrets out of workflow files, inputs, logs, artifacts, and pull-request content.
- Make workflow changes in a pull request and inspect the resulting checks before merge.
- Report failed, skipped, unavailable, and unverified checks accurately.

## Must never do

- Never invent package scripts, test paths, runtime versions, credentials, deployment targets, environment names, or security guarantees.
- Never print, commit, echo, or transmit secret values.
- Never run untrusted pull-request code with write permissions or secrets.
- Never use pull_request_target to check out and execute untrusted pull-request code.
- Never add deployment, release, publication, destructive, or external write-capable steps to this starter without separate design and explicit maintainer approval.
- Never broaden the GitHub token permissions merely to make a failing workflow pass.
- Never suppress failures with success-shaped fallbacks or remove existing checks without understanding their purpose and getting maintainer review.

## Should and should not

- Should prefer existing package managers, lockfiles, documented developer commands, deterministic checks, and bounded timeouts.
- Should pin third-party actions to full commit SHAs where practical and follow the repository update policy.
- Should not add dependencies, services, caches, matrices, or third-party actions without a clear need and understood risks.
- Should not treat a successful placeholder run as evidence that the project builds or tests correctly.
- Should not interpolate pull-request titles, branch names, issue text, commit messages, or other untrusted input into shell commands.
- Should not download and execute remote scripts. Prefer reviewed, versioned dependencies and actions.

The reusable workflow executes configured commands in Bash. Read-only token permissions do not make unsafe commands harmless: CI still executes code on a runner. Keep commands maintainer-reviewed and repository-owned.

## Completion checklist

- [ ] Runtime and version are supported by repository evidence, or none is appropriate.
- [ ] Install and build commands match documented repository tooling.
- [ ] validation-command runs a real, relevant, repeatable check.
- [ ] No secrets or unnecessary permissions were introduced.
- [ ] Workflow YAML parses and the pull-request run was inspected.
- [ ] The pull request states what was verified and what remains unverified.
