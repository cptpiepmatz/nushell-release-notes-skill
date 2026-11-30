# Nushell release notes skill

An agent skill for writing the **User-facing changes (Release notes)** section
of Nushell PR descriptions. It follows the repository's PR template and chooses
an appropriate format based on user impact and complexity.

## Install

Go to your tool's skills directory, then clone the repository there. Replace
`/path/to/skills` with the skills directory used by your tool:

```sh
cd /path/to/skills
git clone https://github.com/cptpiepmatz/nushell-release-notes-skill.git nushell-release-notes
```

The explicit destination names the skill directory `nushell-release-notes`,
matching the skill name rather than the repository name.

## Use

Ask your agent:

> Use the nushell-release-notes skill to write the User-facing changes section
> for my changes.

The agent reads `.github/pull_request_template.md` and the changes, then drafts
standalone release-note text without rewriting the rest of the PR description.
See [SKILL.md](SKILL.md) for the full instructions.
