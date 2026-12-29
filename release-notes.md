# Release Notes -- v0.17.1

> Released: 2026-12-29

A maintenance release. quiltwright renders exactly as 0.17.0 does, with the
same requirements.

## What changed

**An Art Techno logo replaces the indigo one.** It shows what quiltwright
writes: a grid of views, four columns by three rows, with the subject shifting
a little from each view to the next. The README and PyPI page open with its
banner, and the documentation site uses its icon on a black header.

**The development lock closes 30 security alerts.** All are low or medium and
all are in filelock, which moves to 4.7.0. It comes in through virtualenv, a
development tool, so an installed quiltwright never used it. One alert stays
open: Pillow has a medium one with no fixed version yet.

## Upgrading

Nothing to do. `pip install -U quiltwright` brings the new version number and
the new project page.

---

_Full changelog: [CHANGELOG.md](CHANGELOG.md)_
