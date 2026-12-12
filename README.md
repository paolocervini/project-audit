# Project Audit

Audit a **Claude Project** or **ChatGPT Project** in ten minutes: instructions, documents, memory, tools. Free self-check prompt, eight public criteria, a base block of instructions to paste. Optional review by a person.

By [Paolo Cervini](https://www.walkthetalklab.com/cv/) · License: [CC BY 4.0](LICENSE.md)

## Why

A Project works well in its first month. Then instructions stay the same, documents pile up, versions contradict each other, memory fills up. In four real workspaces audited in December 2026, on Claude and ChatGPT, **data rules and test questions were missing in all four**, and outdated documents were present in all four.

Most audit skills out there target developer setups (CLAUDE.md, Claude Code). This one targets **business Projects**: the ones managers and teams use for decisions, documents and client work.

## Use it

1. Open the Project you want to check and start a new chat, with the model you normally use.
2. Paste [`prompts/self-check-en.md`](prompts/self-check-en.md) (Italian: [`prompts/self-check-it.md`](prompts/self-check-it.md)).
3. You get: a file of what the Project can see (A), a self-assessment on eight criteria split into **Design** and **Hygiene** (B), three fixes with the text rewritten, and seven questions only the owner can answer (C).

Or install the Claude skill in [`skills/project-audit`](skills/project-audit/SKILL.md).

Tested on Claude Projects (classic and new) and ChatGPT Projects. Not yet tested on ChatGPT plugins, Microsoft Copilot agents, Gemini Gems.

## The eight criteria (0–2 each, total 16)

**Design**: 1 Purpose and mode (Co-Thinker or Co-Worker?) · 2 Instructions · 4 Every number has an address · 5 Context, not just access
**Hygiene**: 3 Documents · 6 Data rules · 7 Tests · 8 Maintenance

Low Design: rebuild it. Good Design, low Hygiene: bring it up to date, don't rebuild. Actions that run without a person's confirmation (sending email, editing files, memory that saves itself) are always flagged, including for the EU AI Act.

Before the criteria, one question: does this workspace serve the right decision, with the right autonomy? Sometimes the answer is to archive it.

## Human review

A self-check is a Project judging itself: it is lenient and cannot see what it lacks. A reviewed audit by Paolo Cervini (€690, 5 working days, no calls, English or Italian) reruns the tests and adds a strategic reading: [walkthetalklab.com/audit](https://www.walkthetalklab.com/audit/).

## Sources

- Paolo Cervini, *Co-Thinker, Co-Worker, Agent: Three Ways of Working with Generative AI in Organizations*, working paper, Zenodo 2026. [doi:10.5281/zenodo.25120728](https://doi.org/10.5281/zenodo.25120728)
- *The AI You Need at Work* (2025; Italian *L'AI che ti serve al lavoro*)
- *Delegate to AI without losing your judgment* (2026; Italian *Delegare all'AI senza perdere il giudizio*)
