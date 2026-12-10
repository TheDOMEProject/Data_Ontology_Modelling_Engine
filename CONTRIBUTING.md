# Contributing to DOME

Thank you for being here. DOME is early and small, which means your contribution, whatever its size, can shape the project. You do not need to be an expert, and you do not need to ask permission to start.

## Ways to contribute

- **Give feedback on the spec.** Read [the draft](spec/ontology-spec-v0.1.md) and tell us what is confusing, wrong or missing. This is the most valuable thing you can do right now.
- **Model your own domain** in the spec's format and report where it did not fit.
- **Pick up an issue.**
  - `good first issue`: well-defined, friendly to newcomers (docs, examples, small tasks).
  - `help wanted`: useful, needs some context.
  - `needs expert`: open design problems where deep experience matters (security, workflows, storage).
- **Review.** Reading and commenting on other people's pull requests is real work and welcome.
- **Write docs and examples.** Plain-language explanations are as important as code.
- **Share your experience** running the tools DOME builds on (Iceberg, Temporal, OPA, Keycloak, OpenMetadata).

If you are unsure where to start, open a thread in Discussions and say what you are good at. We will point you somewhere useful.

## Before you start work

1. **Comment on the issue** to say you are taking it, so two people do not do the same thing. If you go quiet for two weeks we may offer it to someone else, kindly.
2. **For anything bigger than a small fix**, open an issue or discussion first and describe what you plan. A short chat saves a lot of rework.
3. **Big or lasting changes need an RFC** (see below).

## Proposing a significant change (RFC)

Use an RFC for anything that changes the specification, the architecture, a public API, or the licence or governance.

1. Copy `docs/rfcs/0000-template.md` to `docs/rfcs/NNNN-short-title.md`.
2. Fill in: the problem, your proposal, alternatives you considered, and the risks.
3. Open a pull request. Discussion happens there.
4. After at least **seven days** of discussion, maintainers decide: accept, reject with reasons, or ask for changes. Decisions and reasons are written down in the RFC.

## Making a change

1. Fork the repository and create a branch with a short descriptive name.
2. Make your change. Keep pull requests focused: one idea per pull request is easier to review and faster to merge.
3. Update documentation and examples that your change affects.
4. **Sign off your commits** (see below).
5. Open a pull request. Describe what changed and why, and link the issue.
6. A maintainer will respond within about a week. If it takes longer, a polite nudge is welcome.

### Commit messages

Short summary line (about 50 characters), a blank line, then an explanation of what and why if needed. Example:

```
Add inventory example ontology

Shows a many-to-many link with a join dataset and one Action
with a validation rule. Refs #12.
```

## Sign-off (Developer Certificate of Origin)

DOME uses the [Developer Certificate of Origin](https://developercertificate.org/) (DCO) instead of a contributor licence agreement. It is a simple statement that you wrote your contribution, or have the right to submit it, under the project's licence.

Sign off every commit by adding `-s`:

```
git commit -s -m "Add inventory example ontology"
```

This appends a line like the following, using the name and email in your Git settings:

```
Signed-off-by: Your Name <you@example.com>
```

Forgot? Fix the last commit with `git commit --amend -s --no-edit`. For several commits, `git rebase --signoff main`. A bot or maintainer will remind you if one is missing, and no one will be upset.

## Licence of contributions

DOME is licensed under the **Apache License 2.0**. By signing off, you agree that your contribution is licensed under it. Do not copy code or text from other projects unless its licence is compatible with Apache 2.0 and you say where it came from in the pull request.

## Using AI tools

AI assistants are fine for drafting, but you are responsible for what you submit. Read and understand everything, check that it is correct, and say in the pull request if a substantial part was machine-generated. Pull requests that look unreviewed will be asked to be reworked.

## Reporting security problems

Please do not open a public issue for a vulnerability. Email **projectdome2026@gmail.com** with details. We will acknowledge within a week and keep you informed.

## Being kind

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md). Disagreement about ideas is healthy; disrespect toward people is not.

## Governance (for now)

The founder, Sai, and the first maintainers make decisions in the open, through issues and RFCs. The long-term aim is neutral governance under a foundation, so no single person or company controls DOME. If you want to help shape that, say so in Discussions.
