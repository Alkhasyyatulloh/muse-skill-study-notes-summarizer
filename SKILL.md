---
name: muse-skill-study-notes-summarizer
description: Turn raw class or book notes into a structured summary with key terms, examples, and self-test questions.
---

# Study Notes Summarizer

## Purpose

Turn raw class or book notes into a structured summary with key terms, examples, and self-test questions.

Use it when: Your notes are long, messy, and hard to revise from.

It produces: A layered summary: one-paragraph overview, section notes, glossary, and recall questions with answers hidden below.

## Inputs to gather

- The raw notes or transcript
- Subject and level (school, university, self-study)
- Exam or goal, if any
- Time available to revise

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Find the structure

Detect the main sections and the claim each section supports; keep the author's order unless it is clearly broken.

### 2. Compress, do not distort

Shorten by removing repetition, not by dropping caveats, numbers, or definitions.

### 3. Build the glossary

Define each key term in one plain sentence using the notes' own wording where possible.

### 4. Add one example per idea

Use examples from the notes first; mark any new example as illustrative.

### 5. Test recall

Write questions that require explaining, not just recognising, and put answers after a clear break.

## Output format

A layered summary: one-paragraph overview, section notes, glossary, and recall questions with answers hidden below.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A layered summary: one-paragraph overview, section notes, glossary, and recall questions with answers hidden below.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Do not add facts that are not in the notes without labelling them.
- Never write a student's graded assignment for them; summarising their own notes for revision is fine.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Intermediate (Sedang) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
