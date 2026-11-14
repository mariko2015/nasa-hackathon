# STATUS

_Last updated: 2026-11-14._

## Where we are

- **Repository contents:** documentation only. It holds the ignore rules, the agent and teammate working rules, product intent, the challenge statement with its official source PDF, and the rules, timeline and claims policy.
- **Not present yet:** application code, data pipeline, contracts or schemas, scientific datasets or kernels, site catalog, frontend, backend services, build tooling and tests. No feature of the product can be run from this repository yet.
- **Scientific results:** none. No lunar number has been computed in this repository.

## Checks on the current contents (2026-11-14)

| Check | Result |
| --- | --- |
| SHA-256 of [the source PDF](sources/challenge-statement-2026.pdf) against the digest quoted in [statement.md](challenge/statement.md) | Match (`9e23c63c…e7be2f`) |
| [statement.md](challenge/statement.md) read against the PDF text (ask, objectives, considerations, background) | Consistent; the closing "own additions" section is the team's note, not NASA text |
| Relative Markdown links in all repository documents | All targets exist |
| Build, tests, schema validation | Not applicable: no code or contracts exist yet |

## Open items

| Item | Needed by | Where |
| --- | --- | --- |
| Read the official submission and judging guides; record the deadline, time zone and demo limits with their source | Before submission | [rules-and-timeline.md](challenge/rules-and-timeline.md) |
| Organizer's answer on pre-event preparation, and the disclosure wording for the project page | Before submission | [rules-and-timeline.md](challenge/rules-and-timeline.md#pre-event-work-disclosure) |
| Check the Resources tab of the official challenge page (not included in the PDF) | Before choosing datasets | [statement.md](challenge/statement.md) |
| Choose a license for the repository | Before publishing the code | [README.md](../README.md#license) |

## Next steps (plan, nothing below exists yet)

Planned order of capabilities. Each is added, checked and recorded here before the next one starts.

1. Shared conventions and baseline result contracts: sites, UTC times, units, intervals, missing states and provenance.
2. Scientific inputs: dataset and kernel manifest with sources and checksums, fetched outside Git.
3. Site catalog and observer geometry.
4. Sun and Earth directions from ephemeris.
5. Terrain horizon from LOLA topography.
6. Sun and Earth visibility against the terrain horizon.
7. Visibility intervals, events, durations and longest gaps.
8. Packaged results with provenance.
9. Application shell, then single-site views, site comparison and date planning.

Optional extensions come only after the baseline (direct sunlight and Earth visibility for the curated sites) works end to end.
