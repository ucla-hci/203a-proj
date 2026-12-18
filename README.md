# ECE 203A Winter 2027: team repo

Template: <https://github.com/ucla-hci/203a-proj>

Your team keeps all its work for ECE 203A (Human Factors in AI) in one repo made from this template:
the mini project in `mini-project/` and the course project in `project/`.
Course site: <https://courses.hci.prof/203a>

## Set up (once per team)

1. Click **Use this template → Create a new repository**. Make it **private**.
2. Add the teaching staff as collaborators (Settings → Collaborators): `hotnAny`
3. Add your teammates as collaborators.
4. Replace `T00` with your team code (e.g. `T07`) in every file name and ID under `mini-project/`.
5. Submit the repo link through the form on the course site (see the deadlines below).

## Deadlines and what is graded

| Deliverable | Where in this repo | Due | How you hand it in |
|---|---|---|---|
| Mini project data | `mini-project/` | Wed 1/27 | Repo link through the mini project form |
| Project proposal | `project/proposal.pdf` | Wed 2/3 | Repo link through the proposal form |
| Paper checkpoint 1: Introduction + teaser figure | `project/paper/` | Mon 3/1 | Push to the repo |
| User study protocol (the paper's User Study section) | `project/paper/` | Wed 3/3 | Push to the repo |
| Paper checkpoint 2: System Design section | `project/paper/` | Wed 3/10 | Push to the repo |
| Final paper | `project/paper/` and `project/paper.pdf` | Fri 3/19 | Push to the repo |
| Sources: code, design files, study materials and data | `project/system/`, `project/design/`, `project/study/` | Fri 3/19 | Push to the repo |

Each deliverable is graded as the repo stands at its deadline. A missed checkpoint costs 5% of your
course grade. `project/README.md` has the details and the LaTeX paper starter.

If you form a new team for the course project, either make a new repo from this template or build on
one member's mini project repo. Either way, merge or move the mini project data you use into the
course project repo, and submit its link with the proposal.

## Mini project: what goes where

| File | One per | What it holds |
|---|---|---|
| `mini-project/interviews/T00-I1-transcript.md` | interview | De-identified transcript |
| `mini-project/interviews/T00-I1-summary.md` | interview | Who you talked to, which AI tools they use and for what, coded quotes |
| `mini-project/survey/T00-survey.csv` | team | Your survey responses, exported from your copy of the class Google Form |
| `mini-project/findings.md` | team | 3–5 claims, each backed by evidence IDs |
| `mini-project/interview-guide.md` | team | Starter questions; adapt them to your field |
| `mini-project/consent-statement.md` | — | Read it verbatim at the start of every interview |

Copy the two interview files for each further interview: `T00-I2-…`, `T00-I3-…`.
Survey: make your own copy of the class Google Form (shared on the course site), keep the questions
as they are, and send your copy's link to respondents. When you are done, export the responses as
CSV (Responses → Download), add a first column `response_id` numbering the rows `T00-R01`, `T00-R02`,
…, delete any names or email addresses respondents gave, and save it as
`mini-project/survey/T00-survey.csv`.

### IDs

- Team: `T07`
- Interview: `T07-I1`, `T07-I2`, …
- Quote: `T07-I1-Q1`, `T07-I1-Q2`, … (numbered within each interview)
- Survey response: `T07-R01`, `T07-R02`, … (the `response_id` column of your survey CSV)

Every claim in `findings.md` cites IDs. Cited IDs are checked automatically, so a typo makes your
claim unsupported. Keep the file names and IDs exactly in this form.

### De-identification

Before you commit a transcript, replace:
- names of people with a role in brackets: `[PI]`, `[labmate]`, `[student]`
- names of institutions, labs, and companies: `[external university]`, `[our lab]`, `[pharma company]`
- project names, grant numbers, places, and dates that could identify someone: `[project]`, `[city]`

Keep the AI tool names (ChatGPT, Gemini, …): they are the data.

Never commit audio or video recordings. `.gitignore` blocks common recording formats; store and
delete recordings as the consent statement says. A file once pushed stays in the git history even
after you delete it.

### Scope

In scope: general-purpose conversational AI assistants (ChatGPT, Gemini, Claude, Copilot, and
similar), including deep research, file and data analysis, code execution, and agent mode.
Out of scope: domain-specific models (e.g., AlphaFold) and AI built into field-specific software.
