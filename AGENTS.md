# AGENTS.md — DanceAutism Wiki

This is the **GitHub wiki repo** for the BrainDance / Movement4Brain project: a webcam-driven movement
game built on Anne Green Gilbert's BrainDance methodology for neurodivergent players.

**This repo is documentation only. No code ships from here.** It is the design source of truth that the
Unity project reads from.

- Implementation repo: `../Movement4Brain/` (Unity 6, see its `AGENTS.md`)
- Pose-detection CLI: `RutgersGRID/m4m`

## What matters most here

`Screenflow.md` is the spec for the **27-screen vertical slice** and is the most load-bearing file in the
repo — the Unity project builds directly against it. Its "General Notes" section defines global rules
(layout zones, type scale, contrast backgrounds, mandatory controller navigation, back button on every
screen) that constrain every screen below it.

**When you change General Notes, you are changing 27 screens at once.** Say so in the commit message.

Other primary docs: `Project-Overview.md` (vision, scope, RITEC-8 + SDG alignment),
`Technical-Implementation.md` (motion capture, pose detection, data handling),
`accessibility-inclusivity-wiki.md`, `Ritec-8-Framework.md`, `user-personas-journey-wiki.md`
(Alex, Maya, Jamie, Dr. Taylor — the personas the other docs reason about by name),
`development-roadmap-wiki.md`, and the sprint reports.

## Conventions

- **Flat structure.** GitHub wikis don't do folders for pages — every page is a top-level `.md` whose
  filename is its title (hyphens become spaces). Don't reorganize into directories; it breaks the wiki.
- **Page names are URLs.** Renaming a file breaks every inbound link. If you must rename, grep for the old
  name across the repo first.
- **Screenflow images** live in `Screenflow_Images/`, named `<n>__<Screen-Name>.png` matching the numbered
  sections in `Screenflow.md`. They are referenced by absolute `raw.githubusercontent.com` URL, not by
  relative path — relative image paths don't render in the GitHub wiki UI.
- These same PNGs are mirrored into `Movement4Brain/Assets/SliceImages/`. **If you add or rename a
  storyboard, update both places**, or the Unity side silently drifts from the spec.

## Accessibility is the subject matter, not a checkbox

The audience is autistic children and young adults with varying mobility, and the input device is a
webcam. When writing or revising specs, hold to what the existing docs already commit to: text always on a
contrast background; a user-adjustable type scale with sensible min/max; full controller/mouse operability
(never gesture-only — that excludes players with mobility issues); every optional stimulus toggleable;
Sitting Mode as a first-class path; forgiving, adjustable movement thresholds.

On data: webcam frames and pose data stay local, progress is stored on-device, and research collection is
anonymized and IRB-gated. Don't write specs that quietly assume otherwise.

## Writing style

Markdown, sentence-case headings, `##` per screen or major section. The docs frequently carry a
**User Impact** block naming the personas — keep that pattern when extending them; it's how the team ties
technical decisions back to real players.
