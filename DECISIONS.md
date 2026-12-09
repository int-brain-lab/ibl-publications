# ibl-publications — plan & decisions

Goal: one canonical, public list of IBL scientific publications, used as the single
reference for the citation metrics, the website's "our publications" page and anyone
building a RAG on IBL papers.

## Requirements

- One canonical list of IBL publications, public.
- Adding a publication is simple enough for a non-developer admin.
- Versions of a paper (preprint, published article) are grouped: all are tracked for
  citations, one only is OCR'd for the RAG.
- Citation snapshots, cumulative or over a period.
- A report of new citing works every two weeks, posted to Slack.
- The OCR'd papers are never published: they stay in the private `ocr-papers` repo.

## Scope: publications only, identified by DOI

- The list holds **scientific publications** (articles, reviews, preprints, conference
  papers), each version identified by its DOI and its OpenAlex id (`W…`).
- **Datasets and software are out of scope.** Tested on 2026-12-09: of our three
  dandisets OpenAlex indexes one (000409, latest version only), and 15 of its 17
  citations are auto-generated Pennsieve records; the Zenodo `iblatlas` and `ONE`
  records have no citations; software names collide with unrelated works. Full-text
  mention searches were rejected: noisy and not DOI-based. Datasets and software are
  measured by their downloads in `ibl-impact` (DANDI, PyPI).

## Repositories

| Repo | Visibility | Role |
|---|---|---|
| `int-brain-lab/ibl-publications` | public | the list, the "add a publication" issue form and its Action, the published `publications.json` / `.csv` |
| `int-brain-lab/ocr-papers` | private | PDFs, OCR'd markdown, RAG indexing; reads the list from `publications.json` |
| `int-brain-lab/ibl-impact` | private | daily OpenAlex collector into Postgres `ibl_impact`, bi-weekly Slack report |

- The list (yaml) records **what we track**; Postgres records **what we measured**.
  `publications.db` leaves git: the citation history lives only in Postgres (backed up
  by RDS), like the other `ibl-impact` sources.
- The list is copied from `ocr-papers/data/publications.yaml` without its git history
  (two days of PRs).

## The list: `publications.yaml`

One entry per **paper**, its versions grouped:

```yaml
- id: W4403947805          # paper id: OpenAlex id of its first version when registered, never changes
  title: Reproducibility of in vivo electrophysiological measurements in mice
  rag: true                # this paper is in the RAG
  versions:
    - W7111881089          # 2025-05-12 article, eLife        (comments written by the Action)
    - W4403947805          # 2024-10-31 preprint, bioRxiv
```

- The paper `id` is a stable key for Postgres and the website: it does not change when
  a published version is added, nor when its version disappears in an OpenAlex merge,
  so it need not be one of the current `versions`.
- `rag` is set per paper, never per version. Which version is OCR'd follows a rule
  (below), so it cannot go stale.
- Version comments (date, type, venue) and sorting are written by
  `uv run build.py --annotate`, never by hand.
- `build.py` validates the list against OpenAlex on every PR, and on each merge to `main`
  publishes `publications.json`, `publications.csv` and a searchable page (`site/index.html`)
  to GitHub Pages (no bot commits on `main`); a weekly run refreshes the metadata.
- `publications.json` carries, per paper, the title, `rag`, `main` (published version
  if any, else latest preprint) and per version the OpenAlex id, DOI, type, date, venue
  and authors. Its schema is a contract with the website.
- Venue: the journal or conference of a published version, else the repository
  (bioRxiv, arXiv); indexes such as PubMed are never a venue.

## Adding a publication (admins)

- A GitHub issue form "Add a publication": DOI (or OpenAlex id), "include in the RAG".
- An Action resolves it on OpenAlex, attaches it to an existing paper when it is a
  version of one (title match), comments the match on the issue (title, date, type,
  venue, paper it was attached to) and opens a PR changing the yaml.
- A developer checks the match and merges. A wrong attachment is fixed by moving the
  id between `versions` lists in the PR.

## Versions and the RAG rule

- Every version is tracked for citations; citations are summed per paper.
- The RAG holds **one version per `rag` paper**: the published version if the list has
  one, else the latest preprint.
- `ocr-papers` gets `papers rag status`, comparing that rule with the markdown files
  present: versions to OCR (with missing PDFs) and superseded versions to remove; and
  `papers rag sync`, which applies it, then reindexes.
- Preprint → published playbook: (1) admin adds the published DOI through the issue
  form, the Action attaches it to the paper; (2) merge; (3) developer runs
  `papers rag status`, drops the PDF in `data/raw_pdfs/`, runs `papers rag sync`. The
  preprint stays in the list and keeps being tracked.
- The daily collector searches OpenAlex for a published version of every preprint-only
  paper and lists likely matches under "action needed" in the Slack report.
- OpenAlex merges duplicate works, and also merges preprints into their published
  article: on 2026-12-09, 7 listed ids had been merged since 2026-10-28 (5 preprints
  into their article, 2 duplicate preprints). A merged paper then has a single version
  on OpenAlex, its citations combined. `build.py` fails on a merged id and names its
  target, so the list is corrected by PR rather than silently diverging; the collector
  reports merges under "action needed".

## Citation collector (`ibl-impact`, source `openalex`)

Runs in the existing daily cron, reads `publications.json`, writes to Postgres:

| Table | Key | Content |
|---|---|---|
| `pub_paper` | `paper_id` | the list mirrored each run: title, `rag` |
| `pub_work` | `openalex_id` | one row per version: `paper_id`, DOI, type, date, venue |
| `pub_work_snapshot` | `(date, openalex_id)` | OpenAlex's `cited_by_count`, `fwci` |
| `pub_citing_work` | `openalex_id` | DOI, title, type, publication date, venue, `is_ibl` |
| `pub_citation` | `(cited_id, citing_id)` | `first_seen`, `last_seen` |

- Citation edges are fetched with batched `cites:W1|W2|…` filters (about 2000 citing
  works, a few dozen requests a day).
- **Cumulative**: `pub_work_snapshot.cited_by_count`, summed per paper, is the headline
  figure (OpenAlex's own count, like `dandi_totals`). Edges give the detail; small
  differences between the two are expected.
- **Per period**, two cuts: by the citing work's `publication_date` (full history from
  the first run) or by `first_seen` (new to us; history starts at the first run).
- `is_ibl` marks citing works that are themselves versions in the list
  (self-citations); reports and dashboards exclude them by default.
- An edge that disappears upstream keeps its row; `last_seen` stops advancing.
- Keyed by calendar date, so reruns on the same day are idempotent.

## Bi-weekly Slack report

- `ibl-impact report --since 14d`, from a second cron line on mbox2, every other Monday.
- Content: new citing works (`first_seen` in the period, self-citations excluded),
  grouped by the IBL paper cited; then "action needed" (likely published versions of
  preprints, redirected ids).
- Posted with a Slack incoming webhook bound to the channel (`SLACK_WEBHOOK_URL` in
  mbox2's `.env`): one secret, cannot post anywhere else.
- The first useful report comes two weeks after the collector goes live: earlier edges
  all share the first run's `first_seen`.

## Grafana

- The Impact dashboard moves from Infinity (live OpenAlex) to the `ibl_impact` Postgres
  datasource, one row per paper.
- This retires `ocr-papers/.github/workflows/update-grafana.yml` (never ran, no
  `GRAFANA_REPO_TOKEN`) and `.github/scripts/update_grafana_work_ids.py`.
- Counting papers rather than versions settles the type filter: 56 papers over 64
  versions; preprint-only papers count once.

## OpenAlex access

- Since 2026 OpenAlex meters requests: 1000 credits/day without a key, 1 credit per
  list request. The collector needs well under 100 a day.
- An API key (`OPENALEX_API_KEY`, optional) is used when set, on mbox2 and as a secret
  of the `ibl-publications` Action. Existing IBL key: to check.

## Order of work

1. `ibl-publications`: list migrated to the paper format, `publications.json` on GitHub Pages.
2. `ibl-impact`: OpenAlex collector and Postgres tables.
3. Grafana Impact dashboard on Postgres; retire `update-grafana.yml`.
4. Slack report.
5. Issue form and resolving Action.
6. `ocr-papers`: read the list from `publications.json`, `papers rag status/sync`,
   playbooks on the dev site.

## Open

- Slack channel, and who creates the Slack app and webhook.
- OpenAlex API key.
