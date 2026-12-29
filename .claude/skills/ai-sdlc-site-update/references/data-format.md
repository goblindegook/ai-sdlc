# Site content: the files and how to edit them

All site content lives in `<site>/content/`, one JSON file per kind of item. Each item is written exactly as the
site shows it; there is no other layer. Pages, filters, the overview and the Evidence page's "Used in" lists are
all built from these files, so editing them is the whole job.

| File | Holds |
|---|---|
| `content/recommendations.json` | Adopt, Avoid and Trial items (Trials show on their own page) |
| `content/challenges.json` | Hard problems with no "stop doing this" answer, and open questions where sources disagree |
| `content/evidence.json` | Every source the site cites, once each |
| `content/topics.json` | The nine topics, in site order, with each topic's two "Why" lines on the overview |

## Every item

- `id`: lowercase words joined by hyphens, made from the title (`keep-context-lean`). It is the item's anchor in
  links, so never change the id of an existing item; changing its title is fine. New ids must be unique across all
  files.
- `topics`: every topic it bears on, at least one. The first is the one it sits under on the overview and in sort
  order. Topic slugs, in site order: `specification`, `testing`, `looping`, `reviewing`, `delivery`, `security`,
  `measuring`, `understanding`, `teamwork`.
- `updated`: UTC time of the last change to this item, ISO format (`2026-11-04T11:31:00Z`). Set it on every item
  you add or change, and leave it alone on items you don't touch. It records what changed when, the footer date is
  the latest one, and the skill's next run starts from the latest one. Only a change a reader would see in the
  item's own text, ring, evidence or signals counts. Renaming, reordering or reassigning topics does not: leave
  `updated` alone, or the next run starts later than the last real update and skips wiki notes ingested in between.
- `added`: UTC time the item went on the site, same format as `updated`. The item shows only its day ("Added 19
  November 2026"), followed by "Updated ..." when `updated` falls on a later day. Set it once on a new item, equal
  to its `updated`. When a Trial is promoted to Adopt or Avoid, set it to the time of the promotion, so the date
  shows when the practice became a recommendation. Leave it alone on every other change, a demotion to Trial
  included.
- `evidence`: ids from `content/evidence.json`. The build fails if one doesn't exist.

`src/content.config.ts` checks every field (types, topic slugs, rings, kinds, date formats, no unknown keys) and the
build fails on a mismatch; `src/data/index.ts` checks that ids are unique across all files.

## recommendations.json

```json
{
  "id": "short-imperative-title",
  "title": "Short imperative title",
  "ring": "trial",
  "score": { "payoff": 3, "odds": 2, "ease": 4 },
  "topics": ["testing", "delivery"],
  "summary": "What to do in your own team, then why in one plain sentence. No study names or figures.",
  "signals": ["Something the team can count in its repo, CI, PRs or spend", "Another one"],
  "evidence": ["author-venue-year"],
  "added": "2026-11-04T11:31:00Z",
  "updated": "2026-11-04T11:31:00Z"
}
```

- `ring`: `adopt` only when a study, benchmark or telemetry measured it; `trial` for opinion, n=1, vendor or
  untested claims; `avoid` when evidence shows it fails or costs more for no gain. Name avoid items for the thing
  to avoid ("Agent-run TDD on a clear spec"), not "Don't ...". Change the ring of an existing item only after the
  owner approved it in this run.
- `score`: trials only, and every trial needs one. It orders the Trials page, most promising first; readers see the
  order and the "Promising" tag, never the numbers. Each part is 1 to 5, judged for the teams the trial applies to:
  - `payoff`, if it works: 5 prevents a serious incident, bad code shipping or a large bill; 3 a clear but modest gain;
    1 barely matters.
  - `odds`, that it works: 5 several measurements of the practice point the same way; 4 one does, or several measure
    the problem it targets; 3 one source measures the problem, or several practitioner or vendor reports agree; 2 one or
    two such reports, or mixed evidence; 1 opinion or nothing. The number of sources alone never raises it.
  - `ease`: 5 a day or two; 4 about two weeks in one team; 3 about a month; 2 a quarter; 1 longer, or specialist work.

  The score is `(2 x payoff + odds + ease) x 5`, out of 100. 90 or more gets the "Promising" tag. Score what the evidence
  supports, not what would earn the tag. Rescore when new evidence changes a part; a score change alone is a
  reordering, so leave `updated` alone. Remove `score` when a Trial is promoted.
- 2-4 `signals`.

## challenges.json

```json
{ "id": "...", "title": "...", "topics": ["testing"],
  "summary": "What goes wrong and what it costs a team, in plain words.", "evidence": ["..."], "added": "...", "updated": "..." }
```

- An unsettled question is a challenge too: title it as the problem ("Nobody knows how much to specify up
  front"), and say in the summary what the sources disagree about, keeping both sides.
- When a new source disputes an existing challenge, extend that challenge's summary rather than adding a second
  item on the same topic.

## evidence.json

```json
{
  "id": "author-venue-year",
  "title": "Author or publisher, venue or year",
  "url": "https://example.org/original-source",
  "kind": "practitioner",
  "era": null,
  "caveat": "preprint",
  "finding": "One sentence on what the source found or claims, with its own numbers if it has any.",
  "topics": ["testing"],
  "added": "2026-11-04T11:31:00Z",
  "updated": "2026-11-04T11:31:00Z"
}
```

- One entry per original URL across the site. Before adding, search `evidence.json` for the URL; if it is there,
  cite its id.
- `url`: the original source, from the source note's `source_url` (or the primary URL its body cites).
- `kind`: `rct`, `study`, `benchmark`, `telemetry`, `survey`, `vendor`, `practitioner` or `essay`. `vendor` is a
  company reporting on a product it sells; `practitioner` is a person, team or company reporting its own practice
  (a bank describing its own setup is practitioner); `essay` is opinion and news.
- `era`: `older` for studies on models released before 2024-09, `early-2025` for Claude 3.5 or 3.7, else `null`.
- `title`: one format for every entry, unique across the file. Keep caveats out of the title.
  - A paper: authors, then venue and year: "Perry et al., CCS 2023", "Mathews & Nagappan, ASE 2024",
    "Gloaguen et al., arXiv 2026". Add a well-known lab in brackets when it helps: "Becker et al. (METR), arXiv 2025".
  - A talk or podcast: speaker, then event or show and year: "Abitbol (Revolut), AI Engineer NYC 2026".
  - Anything else (posts, essays, reports, articles): author or publisher, a short title in sentence case, and the
    year: "James, We learned this lesson already, 2026", "Lopopolo (OpenAI), Harness engineering, 2026",
    "Green (Forbes), AI costs more than the people it replaced, 2026". Name the person when there is a byline, with
    the company or outlet in brackets.
  - The year is when the source was published, not when it was read. A living document (a repository, a pattern
    catalog, a cheat sheet) has no year.
- `caveat` (optional): what a reader should weigh, shown next to the entry: "preprint", "vendor self-report",
  "sells a course on this", "secondhand".
- `topics`: the topics it bears on. The site also adds the topics of every item that cites it.

## topics.json

Change a topic's `why` lines only when the owner approved it; keep two short, plain sentences per topic.
