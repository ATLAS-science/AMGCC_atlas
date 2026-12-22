# AMGCC Authors Atlas

**Open the atlas: https://atlas-science.github.io/AMGCC_atlas/**

A map of the people of **AMGCC, the International Workshop on Autonomic Management of High Performance Grid and Cloud Computing**: a workshop on grids and clouds of computers that manage themselves.

- Every circle is a person who wrote a paper or gave a talk at AMGCC.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's AMGCC papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

AMGCC has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). It began in 2013 with the Cloud and Autonomic Computing Conference (CAC, later ICCAC) in Miami, met with it until 2015 and with SASO in 2016 and 2017, and from 2018 to 2021 with ICAC and its successor ACSOS.

| Host | Conference | Years |
|---|---|---|
| CAC | Cloud and Autonomic Computing Conference (International Conference on Cloud and Autonomic Computing, ICCAC, since 2014) | 2013-2015 |
| SASO | IEEE International Conference on Self-Adaptive and Self-Organizing Systems | 2016-2017 |
| ACSOS (ICAC) | IEEE International Conference on Autonomic Computing and Self-Organizing Systems (International Conference on Autonomic Computing until 2019) | 2018-2021 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the AMGCC galaxy
lies partly inside the galaxy of ACSOS (ICAC), as much as its share of the editions held there.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own: the workshop's own proceedings, or its
  part of a book shared with other workshops (found by the pages of the book's table of contents).
- **Talks** (keynotes, tutorials, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: the keynotes and invited talks of most years, the sessions and session chairs.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
