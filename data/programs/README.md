# Programme files

One text file per workshop, `rm<year>.txt`, copied by hand from the programmes and workshop records
that Tsutomu Sasao keeps for every Reed-Muller Workshop at https://www.lsi-cad.com/RM/RM_history.html:
- RM 1993-2011 and 2015: the programme web pages (`RM<year>_pro.html`);
- RM 2013, 2019, 2021, 2023, 2025: the programmes in PDF (`RM<year>_pro.pdf` or `RM<year>.pdf`);
- RM 2017: the table of contents of the workshop record (`RM2017.pdf`), because the history page
  links the 2019 programme for 2017 by mistake.
The file is named in `data/workshops.yaml` (field `program`).

## Format

One item per line. `|` separates the title from the people, `;` separates people.

```
# RM 2023 (...)
# source: https://www.lsi-cad.com/RM/RM2023.pdf (fetched 2026-12-02)
# Corrections of the page are written here, one by one.
@session Session 1 | Chair One; Chair Two
Title of a paper | Author One; Author Two
@invited Title of an invited talk | Speaker
@panel Title of the panel | Moderator [moderator]; Panelist One; Panelist Two
```

- A line with no `@` is a **paper** of the workshop.
- `@keynote`, `@invited`, `@talk`, `@panel` are talks that are not papers.
  They are shown in the atlas, but they never change the paper numbers.
- `@session` starts a session and names its chairs (the part after `|` may be empty).
  Papers and talks below it belong to that session until the next `@session`.
- A role in square brackets: `[moderator]`, `[organizer]`. Chairs get the role `chair`.
- A fuller name in braces, when the printed one would be mixed up with another person:
  `C. Liu {C. L. Liu}`.
- Lines starting with `#` are comments.

## Rules

- Names are written "Given Surname", as printed. Names printed "Surname, Initial."
  are turned around ("Acosta, A.J." -> "A.J. Acosta").
- An obvious typo of the page is corrected, and the correction is written in a
  comment at the top of the file ("Haraki Sack" -> Harald Sack). Nothing else is changed.
- Affiliations, times and rooms are left out.
- Each file says where it was copied from and when (`# source:` line).
- Known gaps are written at the top of the file with the word `GAP`.
