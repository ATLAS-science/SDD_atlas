# SDD Authors Atlas

**Open the atlas: https://atlas-science.github.io/SDD_atlas/**

A map of the people of **the IEEE International Workshop on Silicon Debug and Diagnosis (SDD)**: a workshop on finding out why a new chip does not work, when it is already made and nobody can look inside with the naked eye.

- Every circle is a person who wrote a paper or gave a talk at SDD.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's SDD papers and co-authors.
Type a name or a word of a title in the search box.

## Where it met

It met with the test conferences ITC and ETS in most years that are known, and with DATE in Dresden in 2010. It had its own organizers and programme committee.

| Host | Conference | Years |
|---|---|---|
| ETS | IEEE European Test Symposium | 2004, 2007 |
| ITC | International Test Conference | 2006, 2012 |
| DATE | Design, Automation and Test in Europe | 2010 |
| (not known) | place not found yet | 2005, 2008, 2011 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the SDD galaxy
lies inside or partly inside the galaxy of the conference it met with most often, as much as its share of the editions with a known programme held there.

## What is inside

The papers, posters and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own, and from the programme pages of the workshop.
- **Posters** make co-author links like papers, but are counted apart.
- **Talks** (keynotes, invited talks, panels) come from the programme pages.
  They are shown with a label and counted apart from the papers.
- **Not complete yet**: the programmes of 2004, 2005, 2008 and 2011, the session chairs of 2006, 2007 and 2010, and the full first names of some authors.
## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper, poster or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
