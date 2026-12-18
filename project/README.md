# Course project

Everything for the course project lives in this folder. Requirements and grading: the Course Project
page on the course site.

| What | Where | Due | Counts as |
|---|---|---|---|
| Proposal slide | `proposal.pdf` | Wed 2/3 | 5% |
| Checkpoint 1: Introduction, with the teaser figure on page 1 (findings may be left empty) | `paper/` | Mon 3/1 | checkpoint |
| User study protocol: the User Study section of the paper | `paper/` | Wed 3/3 | 5% |
| Checkpoint 2: System Design section | `paper/` | Wed 3/10 | checkpoint |
| Final paper | `paper/` (source) and `paper.pdf` (compiled) | Fri 3/19 | 45% |
| Sources: code, design files, study materials and data | `system/`, `design/`, `study/` | Fri 3/19 | with the paper |

A missed checkpoint costs 5% of your course grade. Each item is graded as the repo stands at its
deadline. The instructor must approve the protocol before you recruit participants.

## The paper

`paper/main.tex` is a starter in UIST format (ACM `acmart`, `sigconf`, two columns). Each section is its
own file in `paper/sections/`, and figures go in `paper/figures/`. Build it with `latexmk -pdf main.tex`,
or upload the `paper/` folder to Overleaf. Replace `paper/figures/teaser.pdf` with your teaser figure.

Course rules for the paper: at most 4,000 words of body text (the abstract and all sections;
references, captions, and text inside figures and tables do not count; check with
`texcount -inc -merge -total main.tex` and read "Words in text"); related work is one paragraph in the
introduction, with no separate section; no discussion or conclusion sections; plenty of figures.

## Sources: code, design files, study materials and data

Submit everything the paper and the demo rest on, in these folders. Each has a README with its rules.

| Folder | What goes in it |
|---|---|
| `system/` | The tool's source code, and a README with the commands to set it up and run it |
| `design/` | Sketches, wireframes, mockups, figure source files, and links to files kept in Figma or similar |
| `study/materials/` | Tasks, questionnaires, and interview questions used in the pilot and the user study |
| `study/data/` | De-identified pilot and user study data, named by participant ID (`T07-P01`) |
| `study/analysis/` | The scripts or notebooks that produce every number, table and chart in the paper |

The sources are graded with the final paper, as they stand on Fri 3/19. Never commit API keys
(`.env` is ignored by git) or recordings, and de-identify study data the same way as the mini project
data.
