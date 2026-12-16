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

## Everything else

Put your system's code and study materials (tasks, questionnaires, de-identified data) in subfolders
here, e.g. `src/` and `study/`. Study data follows the same rule as the mini project: de-identify it,
and never commit recordings.
