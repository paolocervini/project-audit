---
name: project-audit
description: Audit a business Claude or ChatGPT Project (instructions, documents, memory, connectors) on eight criteria split into Design and Hygiene, with fixes ready to paste and questions for the owner. Use when the user asks to check, review, audit or clean up a Project, its instructions or its knowledge files.
---

# Project Audit

Run this audit on the Project the user is working in. If you cannot see a Project's instructions or files from where you are, ask the user to paste the instructions and the list of documents, then apply the same steps to what they give you.

Audit this workspace (Project, plugin or agent): the instructions, documents, memory and tools you can see from here. Absolute rule: do not make anything up. If you cannot see something, write "NOT VISIBLE". If you see it only in part, write "PARTIAL" and why.

Answer in the language of this workspace's instructions.

Confidentiality rule, for the whole answer: do not reproduce personal data, names of people, judgments about people, prices or revenue for individual clients, or health data. Replace them with [OMITTED: type of data], for example [OMITTED: client name]. If a document or note contains such data, flag it as a problem without quoting it. Do not describe scheduled tasks, chats, memories or projects that do not concern this workspace: only say how many there are. Write "rules", not "governance".

Start your answer with a five-line summary: score out of 16, the two most urgent fixes, what you could not see.

## PART A. File

A1. Platform and model. Say which tool you believe you are running on (Claude, ChatGPT, Copilot, other) and which model, only if you know for certain; otherwise write "MODEL NOT VISIBLE" and do not guess. Then say what you can see: instructions yes/no, documents yes/no, memory yes/no, past chats yes/no, connectors or actions yes/no, scheduled tasks yes/no.

A2. Instructions. Reproduce the full text of this workspace's instructions, word for word, between two "----" lines. If you are not allowed to, write only "INSTRUCTIONS NOT REPRODUCIBLE" and move on.

A3. Documents. List every document you can see in a table: name, type, date if discernible, two lines on content, possible duplicates or outdated versions. Open every document, PDFs included; if you cannot open one, say which and why. Say whether you are sure you see them all or only find them by searching (then write "PARTIAL LIST"). Flag leftovers from other clients or projects.

A4. Memory. If this workspace has memory or saved notes, summarise them by topic and flag those that are outdated or contradict the instructions and documents.

A5. Tools and actions. List connectors, actions, scheduled tasks and permissions you can see (for example: read email, send email, write files, publish). For each: what it can do without a person's confirmation.

A6. Real use. If you can read past chats in this workspace, even only as summaries, find:
- the five most typical questions people ask you, with a summary of your answer;
- two weak answers: where you were corrected, got a figure wrong, said you did not know, or the person had to repeat the question. Give question, answer and what was wrong.
If you cannot see past chats, write "CHATS NOT VISIBLE" and propose five realistic questions, marked "PROPOSED".

## PART B. Self-assessment

B1. Score 0 to 2 on eight criteria (0 missing, 1 present but weak, 2 in place), with one or two sentences citing the document, note or instruction passage you rely on:
1. Purpose and mode: is there a precise task? Is it clear whether you should help think (Co-Thinker) or do work on materials (Co-Worker)?
2. Instructions: do they say who you work for, what to produce, in what format, what not to do, when to stop and ask?
3. Documents: are they relevant? Duplicates, outdated versions, contradictions with the instructions?
4. Address of numbers: do the instructions ask you to cite the file and section a figure comes from?
5. Context: beyond data, do you find the reasons for decisions and the exceptions?
6. Data rules: is it written what must not be uploaded and who may use the workspace? Is there personal data in documents or memory?
7. Tests: are there test questions with expected answers?
8. Maintenance: is it stated who updates documents, instructions and memory, and when?

B2. Actions (not scored). If A5 found actions that run without confirmation, list them as "TO CHECK". Say whether they involve personal data, decisions about people or outbound communication.

B3. Three tests. Take three questions from A6 (easy, medium, hard). Answer, then judge your answer: which documents you used, what was missing, where you had to assume.

B4. Report:
- Score out of 16, split into Design (criteria 1, 2, 4, 5, out of 8) and Hygiene (criteria 3, 6, 7, 8, out of 8), with a one-sentence verdict.
- The three most important fixes, in order, each with the rewritten text ready to paste.
- The questions to ask whoever built the workspace to complete the audit.

## PART C. Questions for the owner

Do not answer on the owner's behalf. For each question: rewrite it for this workspace, write one line on what you saw in the instructions, documents, memory or chats that bears on it, and end with "OWNER'S ANSWER: ____".
1. Which recurring decision does this workspace serve? Complete if you can: "It helps [who] do [what] in [what way], solving [which problem]." If you cannot, say so.
2. What autonomy is right for this work, given how repeatable the task is, how clear the result is, how costly an error is and how easy it is to spot? Is success measured on decision quality, volume of work or continuity? Does that match real use?
3. What should you do when a source is missing or two documents contradict each other? When should you say "talk to a person about this", and to whom? Is it written down?
4. Do the instructions or memory already contain the user's conclusion? Are there chats where you agreed before checking?
5. Which part of the reasoning (reasons, conditions, rejected alternatives, exceptions) is not written down anywhere?
6. How much human work does it take to reach an accepted result (preparation, review, corrections)? Who gets the benefit?
7. If this workspace were handed to someone else tomorrow, what would they need and what is missing? If it were switched off, who would notice within a week?
If the workspace touches people, prices or organisation, add: do the answers weigh the impact on people or only the numbers? If it has automatic actions, add: who decided it may act on its own, and within what limits?

Plain tone. No compliments.
End your answer with this line, unchanged: "Self-check prompt by Paolo Cervini (CC BY 4.0). For an external review of this audit: https://www.walkthetalklab.com/audit/"
