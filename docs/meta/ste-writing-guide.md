---
title: STE writing guide
domain: meta
type: reference
status: current
last-verified: 2026-12-09
---

# STE writing guide

This guide gives the writing rules for all documents in `docs/`. The rules come from ASD-STE100 Simplified Technical English (STE). The guide also gives project rules that STE does not cover.

## Authority

This guide is a short summary. It is not a copy of the specification. If this guide and the specification disagree, the specification is correct.

Use the current issue of the ASD-STE100 specification and its Dictionary. The specification is available from the ASD-STE100 website.

Specification issue used in this project: to be confirmed (see "Open points").

## Scope

STE applies to English text only. All documents in `docs/` are in English.

STE applies to all prose, including ADR and tradeoff analyses. STE does not apply to the items listed in "Items outside STE".

## Sentence rules

1. Write a maximum of 20 words in a sentence in a procedure.
2. Write a maximum of 25 words in a sentence in a description.
3. Write one instruction in each sentence. Use two actions in one sentence only if they happen at the same time.
4. Put the condition before the instruction. Write "If the scan fails, read the report."
5. Use the active voice. Do not use the passive voice in a procedure.
6. Use the imperative for an instruction. Write "Run the command." Do not write "You should run the command."
7. Put the result of an action in a separate sentence.
8. Use articles (a, an, the) and demonstratives (this, that). Do not remove words to make a sentence shorter.
9. Write "Make sure that" before a check. Keep the word "that".
10. Do not make a noun cluster of more than three words. Break a long cluster into a phrase with "of" or "for".

## Paragraph and list rules

1. Write a maximum of six sentences in a paragraph.
2. Write one topic in a paragraph. Put the topic sentence first.
3. Use a numbered list for steps in a sequence.
4. Use a bulleted list for items that are not in a sequence.
5. Start each item in a list in the same way. Use the same grammar form for each item.

## Word rules

1. Use only words from the STE Dictionary, or words that you declare as technical names or technical verbs (see "Technical names and verbs").
2. Use a word only with its approved meaning and its approved part of speech.
3. Use one word for one meaning. Use the same word every time for the same thing.
4. Do not use idioms, slang, or phrasal verbs that have more than one meaning.
5. Do not use contractions. Write "do not". Do not write "don't".
6. Use the approved verb forms only. Use the infinitive, imperative, simple present, simple past, simple future, and past participle as an adjective.
7. Do not use the progressive tenses, the present perfect, or the conditional.
8. Do not use the -ing form of a verb unless it is part of a technical name.
9. Use "must" for a requirement. Use "can" for a possibility. Check the Dictionary before you use "should", "may", or "might".

Typical replacements. Check each one in the Dictionary before you use it.

| Do not use | Use |
| --- | --- |
| utilize | use |
| ensure | make sure |
| begin | start |
| perform | do |

## Technical names and verbs

A software term is often not in the Dictionary. Examples are the names of tools, files, commands, and protocols.

Project rule: a term that is not in the Dictionary is allowed only if it is in `glossary.md`. The glossary gives the term, its meaning in this project, and its category.

The categories are:

- **Dictionary**: the word is in the Dictionary. The project meaning is the same.
- **TN**: technical name. It names a thing, for example `Trivy`, `SARIF`, or `pre-commit`.
- **TV**: technical verb. It names an action in a technical context, for example "commit" or "scan". Use a TV only if the specification allows it.

Spell out an abbreviation at its first use in a document. Add it to the glossary.

## Safety text

STE uses WARNING and CAUTION for safety text. This project has no risk of personal injury. This project uses these labels:

- **CAUTION**: a risk of data loss, secret exposure, or damage to a production resource. Put the CAUTION before the step that causes the risk.
- **NOTE**: extra information that is not safety text. Use a NOTE sparingly.

Write a CAUTION as an instruction. Example: "CAUTION: Do not commit the `.env` file."

## Items outside STE

STE rules do not apply to these items:

- Front matter.
- Code blocks, commands, and tool output.
- File paths, tool names, and setting names. Write them in backticks.
- Quotes from a tool or a log.
- Data tables, for example a controls matrix or a scoring table. Text outside the table still follows STE.
- Headings. Keep headings short. Use a noun phrase for a description. Use an imperative for a procedure.

## Project rules

These rules are not part of STE.

### Front matter

Each document starts with front matter.

| Field | Value |
| --- | --- |
| `title` | The title of the document |
| `domain` | `meta`, `application`, `dev-environment`, `cicd`, `terraform`, `security`, or `platform` |
| `type` | `tutorial`, `how-to`, `reference`, `explanation`, or `decision` |
| `status` | `current` or `planned` |
| `last-verified` | The date, in `YYYY-MM-DD` format, when you checked the text against its sources |
| `sources` | A list of repository paths. Required for each document that describes the repository |

### Facts and sources

- Write each fact in one place. Link to it from other documents.
- Point each statement about the repository to a file path in `sources`.
- Do not write a statement that you did not check in a source file.
- Write "unknown" when you do not know a fact. Do not guess.
- Update `last-verified` each time you check the text against its sources.

### Format

- Write file names in lowercase with hyphens. Example: `known-gaps.md`.
- Write commands in a code block. Put one command in one block when the reader must run the commands one at a time.
- Use relative links between documents.
- Use a mermaid diagram only when it replaces a long description. Add a short text description of the diagram.
- Write dates in `YYYY-MM-DD` format.
- Write tool versions only in the document that is the source for versions. Link to it from other documents.

### Security text

- Do not write a real secret, key, or account identifier in a document.
- Use `<PLACEHOLDER>` for a value that the reader must supply.

## Examples

| Not STE | STE |
| --- | --- |
| Ensure that the scanner is being run before the image gets pushed. | Make sure that the scan runs before the push. |
| Utilizing Trivy, the pipeline scans the dependencies and fails if something critical is found. | The pipeline uses Trivy to scan the dependencies. If Trivy finds a CRITICAL vulnerability, the pipeline stops. |
| You may want to run Ruff, which will also fix issues. | Run Ruff. Ruff fixes some errors automatically. |
| The container image vulnerability scan result report is uploaded. | The workflow uploads the report of the scan of the container image. |
| The build shouldn't be started without a successful lint. | Do not start the build before the lint passes. |

## Review checklist

Use this list before you ask for a review.

1. Each sentence in a procedure has a maximum of 20 words.
2. Each sentence in a description has a maximum of 25 words.
3. Each paragraph has a maximum of six sentences.
4. Each instruction is in the imperative, in the active voice.
5. Each technical term is in the glossary.
6. Each abbreviation is spelled out at its first use.
7. Each statement about the repository has a source path.
8. The front matter is complete and `last-verified` is correct.
9. The text has no secret and no real account identifier.

## Open points

- Confirm the issue number of the ASD-STE100 specification that the project uses.
- Decide if the project adds an automatic style check later, for example with Vale. The rules in this guide that a tool can check are sentence length, paragraph length, passive voice, and a list of banned words.
