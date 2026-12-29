# Contributing to OSMIL

Thank you for helping improve the **Open Source Military & Safety Reference Collection (OSMIL)**!

## Guidelines

1. **Public & Official Sources Only:** Submit links to official government portals (`.gov`, `.mil`, `.int`), accredited safety organizations, universities, museums, or recognized public archives.
2. **Unclassified & Lawful:** Only submit materials approved for public release (e.g., U.S. DoD `Distribution A`). Do **not** submit:
   - Restricted, classified, or ITAR/export-controlled technical data
   - Instructions for illegal weapons modification, explosives, or unlawful violence
   - Pirated or copyrighted materials hosted without permission
3. **Formatting:** Match the existing Awesome-list style:
   ```markdown
   - **[Resource Title](https://example.gov/path)** — Concise description of what it covers.
   ```
4. **Verify Links:** Ensure the URL loads publicly without requiring paid access.

## Repository Map

```
Osmint/
├── README.md            ← you are here (main index)
├── DOCTRINE.md          ← five doctrine schools hub
├── CURRICULUM.md        ← master curriculum (Common Core + tracks + capstone)
├── doctrine/            ← one file per school
│   ├── american.md
│   ├── russo-ukrainian.md
│   ├── middle-east.md
│   ├── asia.md
│   └── indonesia.md
├── curriculum/          ← one file per track
│   ├── ground.md        ← Track G: ground branch
│   └── aviation.md      ← Track A: aviation & drones
├── MEDIA.md             ← video & archive index
├── LAWS.md              ← gun, public-land & UAS law reference
├── SEARCH-LIST.md       ← working source-hunt checklist (delete when merged)
└── CONTRIBUTING.md      ← contribution guidelines
```

## Pull Request Process

1. Fork this repository.
2. Add your resource in the right place:
   - **Doctrine papers / concept docs** → matching `doctrine/<school>.md` (fill a `🔎 **Needed:**` slot if one exists).
   - **Training manuals / films for a module** → the matching module in `curriculum/ground.md` or `curriculum/aviation.md`.
   - **Equipment operation videos / links** → `EQUIPMENT.md` (fill the matching slot: weapons, vehicles, boats, drones, utility gear).
   - **Warfare guide sources (clips, analyses, manuals)** → `WARFARE.md` (fill the matching slot: terrain, operations, support, levels, factions).
   - **Budget arms lists / dealer / review links** → `ARMS.md` (fill the matching slot: faction, era, class).
   - **Video channels** → `MEDIA.md` (official channels go in the doctrine-school section; FPV/drone channels in the aviation section).
   - **Laws / regulations** → `LAWS.md`.
   - General reference lists → the matching section of `README.md`.
3. If your find answers an open item in [SEARCH-LIST.md](SEARCH-LIST.md), tick it off in the same PR.
4. Open a pull request with a brief note explaining the source's authority and license/release status.
