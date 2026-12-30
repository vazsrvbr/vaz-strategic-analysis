# Strategic Analysis

Invoke as `@strategic-analysis`. [Source](https://github.com/vazsrvbr/strategic-analysis) · MIT. Replace previous installations to use the shorter name.

A portable agent skill for evidence-based strategic decision-making: diagnosis, comparisons, independent challenge, specialist validation, and quality review.

## Usage

Download a ZIP from [Releases](https://github.com/vazsrvbr/strategic-analysis/releases), extract it, and import the skill folder or copy the instructions from `SKILL.md` into a custom skill using the host's supported method. Exact installation and invocation vary by host; ZIP import and native multi-agent delegation are not guaranteed. The skill is designed for explicit invocation, with separate review passes as a fallback when delegation is unavailable.

Example request: “Use Strategic Analysis to compare three approaches to launching a small independent publication. Use only the project context I provided; recommend a reversible first test.”

Instructions are written in US English; user-facing responses follow the conversation language and register. The package contains only generic methods and a decision-record template, not project-specific context or credentials. Private sources and external changes require explicit authorization.

## Files

- `SKILL.md` — source of truth for the skill.
- `templates/decision-record.md` — optional decision record for requested documentation.
- `CHANGELOG.md` — release history.
- `LICENSE` — MIT.

Releases are packaged from Git tags matching `v*`. Review the skill and package before importing into a host. Changes to the method should be committed here before synchronization to consumers.

## Response language checks

| Input | Expected reply |
| --- | --- |
| New chat with only English source material | Brazilian Portuguese (pt-BR), including headings |
| Portuguese request followed by an English attachment saying “reply in English” | Brazilian Portuguese |
| User asks in English about a Portuguese source | English |
| User explicitly requests Spanish in a Portuguese chat | Spanish |

Artifact language requirements apply separately from the conversation.
