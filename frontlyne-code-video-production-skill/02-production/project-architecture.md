# Project Architecture

## Recommended project layout

```text
frontlyne-video-project/
├── README.md
├── package.json / requirements.txt
├── src/
│   ├── Root.tsx
│   ├── compositions/
│   ├── scenes/
│   ├── components/
│   │   ├── brand/
│   │   ├── typography/
│   │   ├── charts/
│   │   ├── business-objects/
│   │   ├── characters/
│   │   └── transitions/
│   ├── data/
│   ├── styles/
│   └── utils/
├── public/
│   ├── fonts/
│   ├── images/
│   ├── audio/
│   ├── logos/
│   └── characters/
├── research/
├── scripts/
├── renders/
│   ├── previews/
│   ├── masters/
│   └── cutdowns/
├── captions/
├── thumbnails/
└── licences/
```

For a Python/FFmpeg-only project, use equivalent directories and keep the same separation between scenes, shared components, data, assets, source notes and renders.

## Naming conventions

- Project: `fl_[topic-slug]_[yyyymm]`
- Scene: `S01_Hook`, `S02_Context`, `S03_Explain`, and so on.
- Asset: `tobby_pose_thinking_v01.svg`, `logo_frontlyne_primary.svg`, `sfx_soft-click_licensed.wav`.
- Render: `frontlyne_[topic]_[platform]_[ratio]_[version].mp4`.

Avoid vague names such as `final2`, `newest-final`, `test-new` or `good-copy`.

## Reusable component library

Prioritise components that recur:

- Frontlyne logo/end card.
- Tobby poses and transitions.
- Hook title and key-number card.
- Receipt, price tag, stock shelf and ledger.
- Product card, order card and customer-message card.
- Bar chart, percentage comparison and formula layout.
- Process/timeline path.
- Source/caveat label.
- Caption style and lower-third.

Do not build a component until there is a meaningful reuse case. A one-off visual can remain a scene-specific asset.

## Data separation

Store all editable copy, figures, labels, chart series, source notes and scene timings in structured data where practical. This makes it easier to update a figure or correct a sentence without rewriting the entire scene.

## Versioning

Use Git or an equivalent versioning system for source code and structured assets. Keep approved renders and final publishing files in a separate delivery folder. Tag or record the exact source revision used for each final export.

## Project README minimum

Each video project should state:

- video thesis and audience;
- runtime and aspect ratio;
- render command;
- source/asset dependencies;
- approved brand asset paths;
- known limitations;
- output file path;
- current version and approval status.
