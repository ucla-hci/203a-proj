# Study

Materials, data and analysis for the pilot tests and the user study.

| Folder | What goes in it |
|---|---|
| `materials/` | Everything a participant sees or does: task instructions, questionnaires (export the Google Form as PDF), interview questions, the consent statement you read |
| `data/pilot/` | De-identified data from the pilot tests with 1–3 scientists |
| `data/study/` | De-identified data from the user study (n ≥ 10) |
| `analysis/` | The scripts or notebooks that turn `data/` into every number, table and chart in the paper |

## Participant IDs

Name each participant with your team code: study participants `T07-P01`, `T07-P02`, …; pilot
participants `T07-PP1`, `T07-PP2`, … Use these IDs in file names (`data/study/T07-P01-log.csv`), in
data columns, and when you quote a participant in the paper (P01).

## Data rules

- De-identify everything before it is committed, following the rules in the top-level README.
- Never commit recordings (git ignores common audio and video files).
- Keep the data as collected; put cleaning steps in `analysis/`, so every number in the paper can be
  traced from a raw file through a script.
- Files over 50 MB go in a UCLA Google Drive folder shared with the teaching staff; list the link here.
