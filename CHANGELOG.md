# Changelog

## [26.12.14] - 2026-12-31

- Version aligned across all ifdd-de repositories (26.12.14).
- `ifdd_ct_version` 26.12.14.
- CI: apt no longer reads the Microsoft packages of the runner image, which
  sometimes answer 403; downloads are tried again.
- `requirements.txt` of the image compiled again (cachetools 8, lxml 6.2,
  SQLAlchemy 2.1.10, urllib3 2.8.1 and others).

## [26.12.13] - 2026-12-31

- Version aligned across all ifdd-de repositories (26.12.13).
- `ifdd_ct_version` 26.12.13.

## [26.12.12] - 2026-12-13

- Version aligned across all ifdd-de repositories (26.12.12).
- Version scheme in the texts: `YY.MM.XY` (before `YY.MM.N`).
- The faker writes the unit of a quantity value as `qudt:hasUnit` (QUDT 3.5.4
  defines no `qudt:unit`); the demo data change accordingly.

## [26.12.11] - 2026-12-11

- Version aligned across all ifdd-de repositories (26.12.11).
- `ifdd_ct_version` 26.12.11.

## [26.11.11] - 2026-11-24

- Version aligned across all ifdd-de repositories: `ifdd_ct_version` 26.11.11.
- Image and CI on Python 3.15: `PYTHON_IMAGE=python:3.15-slim` (was 3.14),
  tests of the template and of the instance on 3.15; `requirements.txt`
  resolved for 3.15 (PyYAML 6.0.3 -> 6.0.4, the first release with cp315
  wheels; all other pins unchanged).
- CI: GitHub Actions pinned to commit SHAs (version as comment),
  `persist-credentials: false` on every checkout; the same in the workflows of
  the instance.

## [26.11.1] - 2026-11-14

- Documentation: the architecture diagram in `docs/en` and `docs/de` is
  PlantUML instead of Mermaid, so it also renders in PDF builds. The Sphinx
  project of the full documentation needs `sphinxcontrib-plantuml`, Java and
  Graphviz instead of `sphinxcontrib-mermaid`. `tests/docs/get_plantuml.sh`
  downloads the pinned PlantUML jar (1.2026.10) for `tests/check_docs.py`; the
  template CI installs Java and Graphviz.
- `ifdd_ct_version` 26.11.1.
- READMEs: a section on the use of large language models; the READMEs no
  longer carry test reports.

## [26.10.3] - 2026-10-30

- `ifdd_ct_version` 26.10.3.
- Lower bounds in `pyproject.toml` raised to the current releases (e.g. Faker
  40.44, requests 2.34.2, PyYAML 6.0.3, SQLAlchemy 2.1.6, Pint 0.26.2,
  networkx 3.7; development: pytest 9.2, pytest-cov 7.1); `requirements.txt`
  of the image compiled again with `uv pip compile --upgrade` (Faker 40.44.0,
  SQLAlchemy 2.1.6, Pint 0.26.2, cachetools 7.2.7, certifi 2026.10.23 and
  others).
- CI: Keycloak 26.8.1 for the integration tests (was 26.8.0).
- Documentation check: Sphinx 9.2.0 (`tests/docs/requirements.txt`).

- New plugins `ts-climate` (example samples of temperature and relative
  humidity for the circuit breakers of the faker profile `energy-grid`) and
  `ts-post` (writes sample records to ts-api, per store in lists), module
  `ifdd.ct.plugins.timeseries`; pipeline `data/pipelines/generate-time-series.yaml`.
- New shared variable `ifdd_ts_api_url` (`IFDD_CT_TS_API_URL`), checked by the
  pre-generation hook. `.env` and `data/` are on the skip list: existing
  instances add `IFDD_CT_TS_API_URL` to `.env` and copy the pipeline by hand.
- `IFDD_CT_TYPE_URL` is used now (base of the property IRIs of `ts-climate`).

## [26.10.2] - 2026-10-14

- `ifdd-ct --markdown`, parameter help texts with `Annotated`, `.env`
  loadable by a shell and the documentation of running ct in a shell (see
  the instance CHANGELOG).
- The pre-generation hook rejects a single quote in `ifdd_be_aspects`
  (`.env` holds the value in single quotes).
- Template CI: sources the rendered `.env` and checks the JSON, checks that
  the hook rejects a single quote, builds the page of `ifdd-ct --markdown`
  with Sphinx (`-W`, without `tests/docs/conf.py`, so broken links fail) and
  runs `--markdown` in the image.
- Documentation of the instance in `docs/en` and `docs/de` (see the instance
  CHANGELOG). Template CI: `tests/check_docs.py` checks that both languages
  match and build without warnings (`tests/docs/conf.py`,
  `tests/docs/requirements.txt`).

## [26.10.1] - 2026-10

First release of the template `ifdd-de/ct`. See the instance CHANGELOG
(`{{cookiecutter.ifdd_ct_prj_slug}}/CHANGELOG.md`) for the content.
