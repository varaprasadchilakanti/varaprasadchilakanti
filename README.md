I build backend systems and AI agents in Python, and I publish tools that say
what they cannot do.

## Open source

**[Reveille](https://github.com/varaprasadchilakanti/reveille)** turns a Git
repository's history into one offline HTML report, and answers scripts and coding
agents in JSON.

- It never changes the Git data it reads and makes no network calls; a clone it
  cannot read safely is refused, not guessed at.
- Its [threat model](https://github.com/varaprasadchilakanti/reveille/blob/v0.10.0/SECURITY.md#threat-model)
  treats the repository it reads as hostile, and lists each attack it has closed with
  a test that fails if the fix is removed.
- It scores people only when asked to, with `--ranking`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/varaprasadchilakanti/reveille/v0.10.0/docs/images/report-dark.png">
  <img src="https://raw.githubusercontent.com/varaprasadchilakanti/reveille/v0.10.0/docs/images/report-light.png" width="720" alt="The top of a Reveille report for a sample repository with invented contributors: summary figures, findings in plain sentences, and a curve of how commits are spread across six people.">
</picture>

## Background

Civil engineering at IIT Hyderabad, with minors in economics and climate change.
