# IBL publications

The canonical list of scientific publications of the [International Brain Laboratory](https://www.internationalbrainlab.com) (IBL).

It is the single reference behind the "our publications" page of the IBL website and the IBL citation metrics. Researchers who want to work on the IBL literature (reviews, text mining, retrieval-augmented generation) can use it as an authoritative set of papers.

## What is in the list

- Scientific publications only: journal articles, reviews, preprints and conference papers. IBL datasets and software are not listed here.
- One entry per paper, grouping all of its versions, e.g. a bioRxiv preprint and the published article.
- Every version is identified by its DOI and its [OpenAlex](https://openalex.org) id (`W…`), from which metadata and citations can be retrieved.

## Using the list

Browse it at **[int-brain-lab.github.io/ibl-publications](https://int-brain-lab.github.io/ibl-publications/)**: search by title, author or journal, sort by date.

| File | Content |
|---|---|
| [`publications.yaml`](publications.yaml) | the source list, edited through pull requests |
| [`publications.json`](https://int-brain-lab.github.io/ibl-publications/publications.json) | generated on every change: per paper, its title and versions with DOI, OpenAlex id, type, date, venue and authors |
| [`publications.csv`](https://int-brain-lab.github.io/ibl-publications/publications.csv) | the same, one row per version |

For example, to get the DOIs of every published version:

```python
import requests

papers = requests.get('https://int-brain-lab.github.io/ibl-publications/publications.json').json()
dois = [v['doi'] for p in papers for v in p['versions'] if v['type'] != 'preprint']
```

## Suggesting a publication

Open an issue with the [**Add a publication**](../../issues/new?template=add-publication.yml) form and give its DOI. A bot looks the work up on OpenAlex, attaches it to the listed paper it is a version of (same title) or adds it as a new paper, and opens a pull request for review by the IBL team. It answers on the issue, also when the DOI is unknown, already listed, or not a publication; editing the issue runs it again.

## Building locally

```bash
uv run build.py               # validate the list against OpenAlex, write site/publications.json and .csv
uv run build.py --annotate    # also rewrite publications.yaml in canonical form
uv run build.py --add <DOI>   # add a work, as a version of a listed paper when the title matches
python -m http.server -d site # preview the page at http://localhost:8000
```
