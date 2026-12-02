# Contributing to RAGrader

Thank you for your interest in contributing! Bug reports, documentation fixes, tests, new model-provider recipes and code changes are all welcome.

## Before you start

- **Questions and bugs:** open a [GitHub issue](https://github.com/glennhkm/RAGrader/issues). Include the component and version, how you run it (dev stack, production stack, Moodle version) and the steps to reproduce.
- **Security problems:** do not open an issue; follow [SECURITY.md](SECURITY.md).
- **Larger changes:** open an issue first to agree on the approach.

## Set up and test

The [Developer Guide](docs/development.md) covers the prerequisites, the `.env` files, running the backend (with or without Docker and model keys), a local Moodle with the plugins mounted, and every test with its expected output.

The short version, from the repository root:

```bash
cd backend && python3.12 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && cd ..
make test            # backend unit tests, network blocked
make lint-php        # PHP syntax of every plugin file
make build-plugins   # the four Moodle ZIPs
```

## Making a change

1. Fork the repository and create a branch from `main` (for example `fix/quiz-review-citations` or `docs/vllm-recipe`).
2. Make the change, with tests:
   - backend: add or update unit tests in `backend/tests/`, especially for API, auth, locking, vector store and grading changes. The unit suite runs with network access blocked, so mock every external call;
   - Moodle plugins: add or update PHPUnit tests in the plugin's `tests/` folder; CI runs them on Moodle 4.5, 5.1, 5.2 and 5.3.
3. Bump versions when the change ships in a component:
   - a Moodle plugin: raise `$plugin->version` (`YYYYMMDDXX`) and `$plugin->release` in its `version.php`; add a database upgrade step when the schema changes;
   - the backend: raise `__version__` in `backend/src/__init__.py`.
4. Add a line to the `## [Unreleased]` section of [CHANGELOG.md](CHANGELOG.md), under `Added`, `Changed`, `Fixed`, `Security` or `Documentation`.
5. Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org/) style: `fix(mod_airagassign): show quiz citations on the review page`, `docs: add a vLLM recipe`, `test(llm): …`.
6. Open a pull request against `main`. Say what changes, why, and how you tested it. All CI checks must pass before it can be merged.

## Rules

- **Licenses.** `backend/`, `scripts/` and `docs/` are MIT; `moodle-plugins/` are GPL-3.0-or-later. Keep the Moodle GPL boilerplate header in PHP files. Contributions are accepted under the license of the folder they change.
- **No secrets and no personal data.** Never commit `.env` files, API keys, real student submissions, names or grades, or runtime `data/` and `logs/` folders. Examples and tests use invented text.
- **Datasets.** Do not commit evaluation datasets or per-item outputs. EngSAF may not be redistributed; only aggregate reports go into `docs/evaluation/`. See [docs/evaluation/README.md](docs/evaluation/README.md#privacy).
- **User-facing text in the plugins** goes through the language pack (`get_string`), in English and Indonesian, never hard-coded.
- **Claims in docs** must be backed by a test or a published evaluation. RAGrader suggests grades for a teacher to review; do not describe it as replacing the teacher.

## Releases (maintainers)

1. Move the `Unreleased` entries to a dated `## [X.Y.Z] - YYYY-MM-DD` section with the component version table, and update the compare links at the bottom of CHANGELOG.md.
2. Merge to `main`, then push an annotated tag `vX.Y.Z` on that commit.
3. The `release` workflow checks that the tag is on `main` and that the changelog section exists, builds the four ZIPs with `SHA256SUMS`, and publishes the GitHub release.
