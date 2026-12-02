# Reed-Muller Workshop Authors Atlas

**Open the atlas: https://zebozebo702.github.io/RM_Atlas/**

A map of the people of the **Reed-Muller Workshop (RM)**, held every two years since 1993:
the workshop on AND-EXOR (Reed-Muller) expressions of logic functions, decision diagrams,
spectral methods, and reversible and quantum circuits. It started in Hamburg in 1993 as the
IFIP WG 10.5 Workshop on Applications of the Reed-Muller Expansion in Circuit Design; since 2009
it is held next to the IEEE International Symposium on Multiple-Valued Logic (ISMVL).

- Every circle is a person who wrote a paper, gave a talk or chaired a session at RM.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's RM papers, talks and co-authors.
Type a name or a word of a title in the search box.

## What is inside

| | |
|---|---|
| Workshops with a programme | 17 of 17 (RM 1993 to 2025) |
| Papers | 287 |
| Invited talks, tutorials, keynotes and panels | 16 |
| Authors of papers | 293 |
| Speakers and session chairs without a paper | 6 |
| Co-author links | 499 |

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

Only from **public pages**: the history of the workshop kept by Tsutomu Sasao,
https://www.lsi-cad.com/RM/RM_history.html, which links the programme (and most records)
of every workshop since 1993.

Each programme was copied by hand into a small text file in [`data/programs/`](data/programs/);
the first lines of every file say which page it was copied from, when, and which typos
were corrected. Dates and places of the workshops are in [`data/workshops.yaml`](data/workshops.yaml).

## What is missing

- **Session chairs** are not given for RM 1997, 1999, 2001, 2003, 2007, 2011, 2015, 2017, 2019 and 2021;
  for RM 2005 they are "to be decided".
- **RM 2017**: the history page links the 2019 programme by mistake, so the list comes from the
  table of contents of the workshop record; one sign in one title was lost in the PDF text.
- Several programmes are *preliminary* or *tentative* (2003, 2005, 2007, 2009, 2011, 2013):
  a few talks may have changed at the workshop.
- Many names, mostly before 2015, are printed with initials only. Affiliations are not recorded.

If you have an old programme or record, please open an issue.

## How a person is found

RM papers are not listed in dblp, so a person is found **by the name as printed**.

1. The same name (ignoring accents, dots and capital letters) is the same person.
2. Short and long spellings of one name are joined: "T. Sasao" and "Tsutomu Sasao"
   are one circle. This happens only when there is exactly one way to do it.
3. Cases that a computer cannot decide were checked by hand (co-authors, topic, university)
   and written in [`data/people.yaml`](data/people.yaml) with the evidence:
   `same` joins spellings ("Alan Mischenko" = "Alan Mishchenko"), `different` keeps them apart.
4. What may still need a look is listed in [`data/name-review.md`](data/name-review.md).

Every person has a label **"How sure"**:
- **sure**: one spelling, or short and long spellings that share co-authors, or checked by hand;
- **check**: a short spelling joined to the only matching full name, but with no shared
  co-author; or a speaker / session chair with no paper;
- **unsure**: initials that fit several people.

Found a mistake (two people joined, or one person split in two)? Open an issue or
a pull request that adds a line to `data/people.yaml`.

## One of several conference atlases

This atlas is built with the same tools and the same data format as the
[IWSBP Authors Atlas](https://github.com/ZeboZebo702/IWSBP_Atlas) and the
[IWLS Authors Atlas](https://github.com/ZeboZebo702/IWLS_ATLAS). Every build also writes
[`docs/exchange.json`](docs/exchange.json) in the shared format described in
[`CONFERENCE-ATLAS.md`](CONFERENCE-ATLAS.md), so that the combined
[Atlas of Science Conferences](https://github.com/ZeboZebo702/Atlas_Science) can follow one person
across conferences.

## Files

| File | What it is |
|---|---|
| `data/atlas.yaml` | settings of this atlas: name, links, texts of the page |
| `data/programs/rm<year>.txt` | the programme of one workshop ([format](data/programs/README.md)) |
| `data/workshops.yaml` | number, year, dates, place and web page of every RM |
| `data/people.yaml` | decisions checked by hand: same person / different people |
| `data/authors.csv` | one line per person: name, other spellings, papers, co-authors, group |
| `data/papers.csv` | one line per paper, talk or session |
| `data/layout.json` | positions of the circles (kept between builds) |
| `docs/index.html`, `docs/atlas.js` | the web page (served by GitHub Pages) |
| `docs/exchange.json` | all data in the shared format of the conference atlases |
| `tools/` | the scripts below |

## Building it again

```
pip install -r requirements.txt
python3 tools/check_atlas.py           # are the data files correct?
python3 tools/build_atlas.py           # build docs/atlas.js, docs/exchange.json, data/*.csv, data/stats.json
python3 tools/build_atlas.py --layout  # the same, with new positions for everyone
```

The page uses [vis-network](https://visjs.github.io/vis-network/) for the drawing.

## Visit counter

The page counts visits with [GoatCounter](https://www.goatcounter.com/). It sets no cookies and
stores no personal data: only the page, the site a visitor came from, the country, the browser
and the screen size.
