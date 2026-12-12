# Copilot instructions for Blender_Vault

## What this repository is
Blender_Vault is the public home for Coneyl Taylor's finished research studies, published alongside Zenodo records. Files here are cited from papers and DOIs, so links and file names must stay stable. It is not a working folder or sketchbook.

## Layout
- `README.md`: what the vault is for, plus a "Published studies" table (study, Zenodo DOI, supporting files).
- `studies/README.md`: the index of studies, split into "3D studies" and "Graphic design studies", plus the recorded software environment.
- `studies/<study-slug>/`: one folder per study, with its working `.blend` file(s) and its own `README.md`. Folder names are lowercase and hyphenated, e.g. `better-bends`.

## Rules
- Never rename, move or delete a published study folder or its `.blend` file. A Zenodo record or paper points at it.
- Never edit `.blend` files. They are binary Blender files tied to a specific release.
- Keep DOIs exactly as written, as full links: `https://doi.org/10.5281/zenodo.<id>`.
- Don't overstate findings. Each study README separates what worked, what did not, and what the study does not establish. Keep that honesty and keep the limits.
- Credit third-party assets and reference footage by name and source. Never imply endorsement by the original creator.
- Licensing: Coneyl Taylor's original text and analysis are CC BY 4.0. Third-party assets keep their own licences. Never write anything that relicenses them.

## Study README structure
Every study README uses these sections, in this order:
1. Title and a one-line summary
2. The question
3. What this file is
4. What worked and what did not
5. Software environment (a table of Blender and Auto-Rig Pro versions)
6. Using the file (download the release, open in Blender, Save As to work on a copy, the paper and DOI)
7. Source asset and attribution (or Source material)
8. Licensing
9. Releases, Zenodo and citation

When a new study is added, also add a row to both index tables (root `README.md` and `studies/README.md`).

## Writing style
- Plain, direct English. Short sentences. Use British spelling for words like "licence" (noun) and "colour".
- Spell the author's name exactly "Coneyl Taylor".
- Give numbers with units and conditions, e.g. "at 90° of left forward flexion".
- Use "Auto-Rig Pro (ARP)" on first mention, then "ARP".

## Software environment
- Blender 5.2.0 LTS
- Auto-Rig Pro 3.79.20

If asked for Blender Python (`bpy`) code, target Blender 5.2 and say which mode (Object, Edit, Pose) the code expects.
