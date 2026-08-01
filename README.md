# creative-apps-scripting-langages
Built as an interactive table: search, language + discipline filters, sortable Application/Language columns, and expandable rows with a "where to start" note, real docs link, and a runnable first script for each app.


# Scripting Languages by Application

An interactive reference for which scripting language drives each creative application — Adobe apps, game engines, 3D DCCs, and post/VFX tools — with version support, strengths, watch-outs, and a runnable first script for each.
created by Shlomo Sam Spaeth for the 2026 AMI conference 
**Live page:** `index.html` 

## Features

- **Search** across app names, languages, versions, strengths and caveats
- **Filter** by language (Python · JavaScript · C# · C++ · Other) and by discipline (Adobe · Game engine · 3D DCC · VFX & post · 2D paint)
- **Sort** by application or language
- **Expandable rows** — each opens a "where to start" note, relevant API tags, a link to the official docs, and a copy-ready first script
- Expand all / collapse all, and a reset for filters

## Applications covered

| Discipline | Applications |
| --- | --- |
| Adobe | Photoshop, Illustrator, Premiere Pro, After Effects, Substance 3D |
| Game engines | Unity, Unreal Engine |
| 3D DCC | Blender, Cinema 4D, Maya, 3ds Max, Houdini |
| VFX & post | Nuke, DaVinci Resolve |
| 2D paint | Corel Painter |


## Editing the content

The source of truth is **`Scripting Languages by Application.dc.html`**. All application data lives in the `DATA` array in its logic script — each entry holds the app name, discipline, language(s), version notes, strengths, watch-outs, the "where to start" text, API tags, docs link, and the code snippet.

After editing the source, regenerate the deployable file (`index.html`) so the published page picks up the change.

