# Candidate Rejection

A Claude skill that drafts personal rejection letters for job candidates. Each letter tells the candidate the actual reason for the decision, based on the resume, the job description and whatever the hiring stage produced.

The recruiter makes the decision and sends the letter. The skill only writes the draft.

The skill comes in two versions with the same rules: [English](en/candidate-rejection/SKILL.md) and [Russian](ru/candidate-rejection/SKILL.md). Either one can write letters in other languages. If you don't name a language, it uses the language of your correspondence with the candidate, then the language of the job posting.

## What it does

- **Works from a short request.** "Reject based on the resume" is enough if the resume and job description are attached.
- **Names one deciding reason.** It does not list every shortcoming. If several reasons are possible and the materials don't settle it, it asks the recruiter.
- **Checks for contradictions first.** If the stated reason conflicts with the scorecard, or interviewers sharply disagree on the topic behind the rejection, it stops and asks.
- **Ties every fact to a source.** The draft comes with a short table showing where each fact came from.
- **Matches the stage.** A resume rejection takes a few sentences. A letter after the final round is the most personal.
- **Discloses AI use.** Each letter ends with a note saying which materials it is based on, that AI was used and that a person reviewed it.

## What it refuses to do

- Invent a reason.
- Write a letter when the reason is age, race, sex, origin, health or similar, even if only hinted at.
- Write a letter when the recruiter wants the real reason hidden from the candidate.
- Send the letter, even if email is connected. It can save a draft on request.
- Reveal scores, internal notes, interviewer disagreements or comparisons with other candidates.

## Installation

Install **one** version, `en` or `ru`. Both use the name `candidate-rejection`, so they would clash if installed together.

**Claude app**

1. Download this repository and zip the `candidate-rejection` folder from `en` or `ru`.
2. In Claude, go to **Customize > Skills**, add a skill and choose to upload it.
3. Select the zip file.

Menu names may change between app versions.

**Claude Code**

From the root of this repository, copy the folder into your personal skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r HR/rejection-skill/en/candidate-rejection ~/.claude/skills/
```

To use it in one project only, copy it to `.claude/skills/` inside that project.

## Quick start

Attach the resume and the job description, then write:

> Reject this candidate based on the resume.

You get the letter, the fact-and-source table and any open questions, such as whose name goes in the signature. Read the text, confirm it, and send it yourself.

## Documentation

- [Usage guide](docs/usage.md): inputs, workflow and letter structure
- [Examples](docs/examples.md): sample letters for each stage, in English
- [Changelog](CHANGELOG.md)

## Folder layout

```
en/candidate-rejection/SKILL.md   the skill in English
ru/candidate-rejection/SKILL.md   the skill in Russian
docs/usage.md                     usage guide
docs/examples.md                  sample letters
CHANGELOG.md
README.md
```

## Before you use it

- **Candidate data.** Resumes, scorecards and transcripts contain personal data. Make sure your company allows them to be processed with Claude.
- **Local law.** Rules on giving rejection reasons differ by country. The skill does not check them and does not give legal advice. Ask your HR or legal team.
- **Human review.** The closing note says a person checked the letter. Only send it if that is true.

## Acknowledgements

Two rules, asking about interviewer disagreement and naming a single main gap, were inspired by the [rejection-feedback skill from ooligo](https://github.com/marius-bughiu/ooligo). The wording here is original.

## License

[MIT](../../LICENSE)
