---
name: nushell-release-notes
description: >
  Write or update the "User-facing changes (Release notes)"
  section of Nushell pull request descriptions.
  Use when drafting or revising this section,
  not the entire PR description.
license: MIT
---

# Nushell user-facing release notes

Write the **User-facing changes (Release notes)** section of a Nushell pull
request description so it can be copied directly into the release notes. Focus
on what changes for users, not on how the code was implemented. Do not rewrite
the rest of the PR description unless asked.

A draft PR may leave this section blank until the PR is ready. A blank section
means the release notes are not yet written, not that there are no user-facing
changes; use `n/a` only after establishing that the change does not affect users.

## Workflow

1. **Read the PR template.** Read `.github/pull_request_template.md` in the
   Nushell repository. Follow its instructions for the release-note section,
   including its section heading, heading levels, and draft conventions. Use
   this skill for more detailed guidance on choosing and writing entries.
2. **Understand the change.** Read the diff and relevant code, tests, and
   documentation. If a PR already exists, also read its title and description
   and any discussion needed to establish the intended behavior. Do not infer
   the user-facing effect from the PR title alone.
3. **Identify the user impact.** Determine what users can do now, what behavior
   changed, and whether existing scripts or interactive workflows need to be
   updated. Note relevant defaults, limitations, and migration steps.
4. **Separate independent changes.** Identify changes that could stand alone
   if moved to different parts of the release notes. Keep explanations of the
   same feature together. See [Multiple independent changes](#multiple-independent-changes).
5. **Choose a variant for each change.** Use the shortest variant that explains
   its impact adequately:
   - No effect on users: **user-agnostic**.
   - A simple, non-breaking change explainable in one short sentence: **small**.
   - More explanation needed, or any breaking change: at least **medium**.
   - Substantial complexity or user impact requiring a structured explanation:
     **large/complex**.
   Choose by user impact and explanation needs, not by diff size or implementation
   complexity alone. Do not mix small entries with medium/large entries; apply
   the grouping rules under [Multiple independent changes](#multiple-independent-changes).
6. **Draft and check.** Apply the writing rules and the chosen variant below,
   then review the final checklist. If essential behavior is unclear, inspect
   further or ask a focused question rather than inventing details.

## Writing rules for every user-facing entry

- **Make it stand alone.** Readers will see the text in a changelog without the
  PR title, description, diff, or discussion. Repeat user-relevant information
  from elsewhere in the PR instead of referring readers to it.
- **Do not refer to the PR.** Avoid "In this PR...", "This PR resolves...",
  "as described above", or similar context-dependent wording. Phrases such as
  "In this version of Nu..." or "This release brings..." are fine, though a
  direct statement of the change is usually shorter.
- **Describe observable behavior.** Name the affected command, flag, setting,
  syntax, or workflow and explain the result for users.
- **Do not describe internal changes or implementation details.** Internal Rust
  changes, refactoring, and technical explanations of the implementation do
  not belong in this section. Keep those in the PR's "Description" section;
  describe only their observable effects here, if any.
- **Be concise and concrete.** Prefer clear prose over implementation summaries
  or promotional language. Include only behavior supported by the change;
  do not invent capabilities, performance claims, or migration instructions.
- **Use examples where they help.** Show a short, representative Nushell command
  or script in a fenced `nu` code block. Include output only when it clarifies
  the behavior. A before-and-after comparison can help explain a change, but
  is not mandatory. Verify examples against the code, tests, or an appropriate
  Nushell version when possible; do not present unverified output as observed.
- **Make breaking changes explicit.** State what no longer works or behaves
  differently and what users should do instead, if a replacement exists. A
  breaking change must never be reduced to a small-change bullet.

## Release-note variants

### User-agnostic changes

#### When to use

Use this when the change has no effect on the user experience, either in the
REPL or when executing scripts, regardless of its size or complexity. Internal
refactoring or development tooling changes may qualify, but check for observable
effects first: performance, diagnostics, defaults, and compatibility can all
matter to users.

#### How to write

Write only `n/a` (or an equivalent no-user-facing-change marker already used by
the project). Do not write a release-note entry about internal work or add a
title. If the PR also contains user-facing changes, describe those instead of
including an `n/a` entry alongside them.

### Small changes

#### When to use

Use this for a simple, non-breaking change whose user-facing effect can be
explained adequately in one short sentence. It will appear as a bullet in an
"Other changes" list rather than as a standalone release-note section.

#### How to write

- Write one short sentence, either on its own or as a single bullet point.
- Name what changed and its effect; do not rely on the PR title for context.
- Do not add a heading or multiple paragraphs. If a useful explanation needs
  several sentences or an example, use the medium variant instead.

Illustrative shape:

```markdown
- `<command>` now accepts `<input type>` as input.
```

Replace placeholders with verified details; do not include placeholders in the
final text.

### Medium changes

#### When to use

Use this when one short sentence is insufficient, but the change can be
explained in a compact prose block without several subsections. Use at least
this variant for **every breaking change**, even a technically small one, so it
does not disappear into an "Other changes" list.

#### How to write

- Add a descriptive, standalone, concise custom title one heading level below the
  existing "User-facing changes" heading. It should make the change clear even
  in a table of contents: prefer "`<command>` accepts `<input type>`" over
  "Command improvements".
- Use inline code spans delimited by single backticks for code in titles,
  including command names, flags, settings, and syntax. This distinguishes code
  from ordinary prose and prevents ambiguous or confusing titles; for example,
  write "`where` accepts closures" rather than "Where accepts closures". Do not
  use fenced code blocks in headings.
- A separate prose paragraph can be used as a medium entry even without a
  heading. Still, always recommend an explicit custom title to ensure the
  intended release-note variant is used, rather than relying on the PR title.
  The body must stand alone in either case.
- Use mainly prose and, where useful, code examples. Explain the new behavior,
  relevant previous behavior, and practical consequences in a short paragraph
  or a few compact paragraphs. Newlines and a few bullets are fine if they
  improve readability.
- For breaking changes, clearly identify the incompatibility and explain how
  to adapt existing commands or scripts, or state that there is no replacement
  if that is the verified situation.
- Include all necessary user-facing context here, even if it is already in the
  PR's "Description" section. Do not refer back to that section or to the PR.

### Large/complex changes

#### When to use

Use this only when the change is too complex for a compact prose block, or its
user impact warrants a more substantial explanation or showcase. Typical
reasons include multiple related aspects of one feature, a multi-step
migration, or behavior that needs several examples to understand.

Do not choose this merely because the diff is large. Avoid turning every PR's
entry into hundreds of words.

#### How to write

- Follow the medium variant's rules for the title, standalone text, and
  breaking-change guidance.
- Start with a brief overview of what changed.
- Add subsections one heading level below the entry title to organize related
  behavior, usage, or migration guidance. Use meaningful titles rather than
  mirroring the implementation's structure.
- Include focused examples showing the important behavior. Use short prose
  blocks and, where helpful, bullet points to keep the explanation readable.
- Give each subsection a purpose; omit background and detail that users do
  not need to understand or use the change.

For heading levels, the repository template uses
`## User-facing changes (Release notes)`, so entry titles use `###` and
subsections within a large entry use `####`. Check the template and adapt to
the actual section heading level rather than changing the rest of the PR's
structure.

## Multiple independent changes

A single code change can produce several independent user-facing changes.
Describe them as separate entries within the same "User-facing changes"
section, subject to these grouping rules:

- Multiple small entries are allowed: use separate bullets when all changes
  are small.
- Multiple medium/large entries are allowed, including a combination of medium
  and large entries. Give each its own custom title so entries can be identified
  and moved independently.
- **Do not mix small entries with medium/large entries.** If the changes would
  otherwise call for both, incorporate each small change into the most
  appropriate medium/large entry instead of making it a separate entry. A brief
  sentence or bullet within that entry is fine; it is part of the larger entry,
  not a standalone small-change entry.
- Make every entry self-contained. Do not refer to another entry with wording
  such as "the change above"; release-note editors may reorder or separate them.
- Split only genuinely independent changes. Related behavior, limitations,
  examples, and migration steps for one feature belong together, using the
  large variant's subsections if needed.

## Final checklist and output

Before returning the text, check:

- Does it accurately describe the implemented user-visible behavior?
- Does it exclude internal changes and implementation details as required by
  the PR template?
- Can each entry be understood after being copied into the release notes,
  without the rest of the PR?
- Is the variant proportional to the explanation needed, with every breaking
  change using at least the medium variant?
- Does the section avoid mixing small entries with medium/large entries,
  incorporating any small changes into the latter when needed?
- Are titles informative in a table of contents and heading levels consistent
  with the repository's PR template?
- Are examples useful and consistent with the change, with no invented output
  or unresolved placeholders?
- Can independent entries be moved without losing context?

Return copy-ready Markdown for the requested section or replacement text,
without commentary about which variant you chose unless asked. When updating
an existing PR description, preserve its section heading and unrelated content.
