# S27 Data Privacy

Draft site for CS 6501 Data Privacy at UVA, Spring 2027. It was copied from the
Fall 2026 CS 4501 site (`f26-dataprivacy`) on 2026-10-27 and is not published
yet.

Planned URL: <https://tianhao.wang/s27-dataprivacy/>

## Changes from Fall 2026

- Course number, term, and audience: CS 6501, January 20-May 4, 2027
  (registrar calendar), graduate special topics.
- Schedule: the Fall 2026 lecture sequence is laid into Spring 2027 weeks.
  Week 8 is spring recess (March 6-14); the first meeting of Week 1 and the
  second meeting of Week 16 fall outside the term. Lab, quiz, and project weeks
  keep their Fall 2026 numbers.
- Project: redesigned as break and repair. Students pick a real, in-use system,
  demonstrate a privacy failure with first-half attack material (pitch in
  Week 7, break report as the Week 10 proposal), then repair it with
  second-half material and re-run the break (poster/demo and report in
  Week 16). Testing rules and responsible disclosure are on `project.md`,
  `policy.md`, and `syllabus.md`.
- Removed: Fall 2026 room, time, Canvas link, and AI student offers that
  expire in 2026.

## Before the semester

- [ ] Fill in section number, meeting days and time, room, office hours, and
      the Canvas link (`index.md`, `syllabus.md`). The schedule says "Class 1"
      and "Class 2" until the meeting days are known.
- [ ] Decide the audience wording for a 6000-level course (undergraduate
      enrollment, preparation list in `index.md` and `syllabus.md`).
- [ ] Review the break-and-repair project pages (`project.md`,
      `project-present.md`, `project-rubric.md`), especially the testing rules
      and disclosure process. Consider checking them with UVA IRB or IT
      security.
- [ ] Confirm or replace the three guest lectures (industry, ORAM, TEEs).
- [ ] Check the schedule: Quiz 1 falls right after spring recess (Week 9), and
      Lab 3 is released in Week 9, one class before DP-SGD and AIM are taught.
- [ ] Decide whether the labs change for a graduate course, then copy them
      from the local, ignored `f26-dataprivacy/labs/` folder.
- [ ] Recheck the AI access list for Spring 2027 student offers.
- [ ] Canvas: exit surveys are 13-15, any 10 earn full credit; set the survey
      group rule "drop lowest = total - 10".
- [ ] Publish: make the repository public, rename `main` to `gh-pages`, enable
      Pages with GitHub Actions, verify the live URL, and add the course to
      `vvv214.github.io/_pages/teaching.md`.

## Local preview

```bash
bundle exec jekyll serve
```

## Publishing

`.github/workflows/pages.yml` builds and deploys the site on pushes to
`gh-pages`. Draft work lives on `main`, so nothing is deployed yet.

## Private material policy

Keep these out of the repository:

- student data and submissions
- grading notes and autograders
- solution notebooks
- lab release folders and checkpoints
- private drafts in `notes/` or `materials/`
- local build products such as `_site/`, `vendor/`, `.venv/`, and `labs/mp-spdz/`
