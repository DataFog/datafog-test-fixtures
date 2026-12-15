# DataFog test fixtures

Synthetic test fixtures and evaluation evidence for DataFog projects. Nothing here contains real personal data.

Fixtures live here, not in each project, when they're large or are evaluation records rather than everyday test inputs. Small fixtures that the regular tests use stay in their project.

## Contents

| Folder | Used by |
| --- | --- |
| [`browser-extension/pdf-112`](browser-extension/pdf-112) | The browser extension's PDF evaluation (`e2e/pdf-112.spec.ts` and `npm run test:pdf`): the issue 112 PDF, a 26-document synthetic corpus, and the [report](browser-extension/pdf-112/REPORT.md) with its evidence |
| [`browser-extension/rampart-1.2.0`](browser-extension/rampart-1.2.0) | A record of the 1.2.0 Rampart and CNN detector comparison: the [report](browser-extension/rampart-1.2.0/RAMPART_EVALUATION.md) and its results. No test reads it |

## Using the fixtures

Clone this repo next to the project, so the two folders sit side by side:

```sh
git clone https://github.com/DataFog/datafog-test-fixtures.git
```

To use another location, set `DATAFOG_FIXTURES` to this repo's path. CI checks out a pinned commit, so changing a fixture here doesn't affect a project until it updates its pin.
