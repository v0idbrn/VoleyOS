# Third-party licenses - VolleyOS Global

All runtime dependencies are free/libre software. No proprietary SDK, no
proprietary service SDK, no telemetry, no analytics.

SPDX license identifier per runtime dependency:

| Dependency | Version | SPDX |
|---|---|---|
| FastAPI | >=0.115 | MIT |
| Uvicorn | >=0.32 | BSD-3-Clause |
| Pydantic | >=2.9 | MIT |
| openpyxl | >=3.1 | MIT |
| Next.js | 15.1.6 | MIT |
| React | 19.0.0 | MIT |
| Zod | 3.24.1 | MIT |
| Tailwind CSS | 3.4.17 | MIT |
| Vitest | 3.0.4 | MIT |
| TypeScript | 5.7.3 | Apache-2.0 |

Development-only tools (pytest, ruff, mypy, testing-library) are likewise
MIT/BSD/Apache-2.0 licensed. This table is verified on every release by
`backend/tests/test_contracts.py`.

No third-party copyright block is reproduced in this repository: every
dependency ships its own licence file inside its distribution, and the
identifiers above are the only attribution this project needs.

## Third-party names

Product, format and organisation names mentioned in the documentation are the
trademarks of their respective owners. They appear only as factual, nominative
references - to describe compatible file formats, official rules or services a
user may already have - and never imply affiliation, sponsorship or endorsement
by VolleyOS Global.
