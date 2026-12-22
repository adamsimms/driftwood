# Agent notes

Kinetic installation software for a Raspberry Pi that drives stepper motors in response to live tide and wave data from Newfoundland. Prefer one issue per chat when the work is mechanical.

Canonical files: [README.md](README.md), [CHANGELOG.md](CHANGELOG.md), `scripts/`, `config/`.

## Private material

Private notes live in the private studio repo (adamsimms/studio). Nothing from studio comes into this repo unless Adam approves it. Never put a phone number or home address here; a global pre-commit guard blocks them.

## Bibliography / Zotero

Zotero is the source library (public library; no project collection yet, ask Adam). Writing to Zotero is publishing: only approved batches. Do not query `~/Zotero/zotero.sqlite`. Do not invent citations.

## Hard rules

- Do not invent hardware that is not in the README or code.
- Motor code runs real steppers; keep `tests/` passing and do not change motion limits without Adam.
- Secrets only via `.env`; see `.env.example`.

Docs policy and the decisions rule (work decision vs proposal choice vs option): [`.cursor/rules/docs.mdc`](.cursor/rules/docs.mdc).

## GitHub

Issues here are about the work. Applications, calls and their deadlines are tracked in the private studio repo, not here. Issue titles have no kind prefix; kind lives on labels.

## Project media

Photos, renders, sound and video never stay in this repo's ignored folders: they are not backed up. They go to the project's media folder, `$MEDIA_DIR` (`30 STUDIO/32 PROJECTS/DRIFTWOOD/`), a local outbox that a daily job copies to off-site storage and clears 14 days after the copies are verified. Older media is fetched from that storage, not read back from `$MEDIA_DIR`. Layout, as in every studio project: `PHOTOGRAPHS/`, `VIDEO/` and `AUDIO/` (each with `RAW`, `EDITS`, `EXPORTS`), `3D/` (`MODELS`, `RENDERS`), `DOCUMENTATION/` (photos and video of the physical work), `TEXTS/`, `RESEARCH/`, and folders named for what they hold. A folder exists only when there are files for it. Inside `3D/MODELS`, `3D/RENDERS` and `DOCUMENTATION`, one dated folder per piece of work: `<YYYY-MM>-<NAME>`. A software project and the media it links stay together in one folder.

## Support

Funder acknowledgements are not recorded here yet. Ask Adam before adding any.
