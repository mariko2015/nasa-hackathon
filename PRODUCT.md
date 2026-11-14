# Product

Product intent for **Lunar Landing Site Navigation**. This describes what the product is meant to be; what exists today is recorded in [docs/STATUS.md](docs/STATUS.md).

## Register

product

## Users

The challenge names three audiences (R5 in the [statement](docs/challenge/statement.md)).

- **Mission planners** are the default user. They compare candidate landing sites and dates under schedule pressure, where a slip of days can change the outcome, and need exact numbers with their conventions.
- **Educators and the public** need plain language, fewer numbers and an explanation of why small changes in place or date matter so much on the Moon.

Judges will often see the product on a projector or laptop.

## Purpose

Show where the Sun and Earth sit relative to a site's real terrain horizon, so a reader can judge power potential (direct sunlight) and direct-to-Earth line-of-sight windows for a site and date, and compare sites and dates quickly (R1–R4). Key readings include solar elevation, time remaining before sunset or Earthset, duration of sunlight and Earth visibility windows (O4, O5, C4, C6).

## Brand personality

Precise, calm, operational. A mission console, not a pitch. Confident about what was computed, explicit about what was not.

## Anti-references

Marketing dashboards with hero metrics, glass cards, gradient text, starfields and neon glows, decorative animation. Anything that styles a number as more certain than its method, or implies delivered power or a working radio link.

## Design principles

- One selection drives every view: the chosen site, date and time update every chart together.
- Every number shows its convention or source nearby (UTC, azimuth from north, terrain resolution, visibility rule).
- Data over chrome: charts get the space; controls stay small and standard.
- Explain in place: the plain-language "why" sits next to the chart it explains and never hides the numbers.
- Limits are visible: "not computed", missing coverage and known uncertainty are shown, not footnoted away.

## Accessibility and inclusion

Target WCAG 2.2 AA contrast. Lit versus shadowed and visible versus blocked are never encoded by color alone. Every control is keyboard reachable; time and date selection uses controls with readable value text. Reduced-motion preferences are respected.
