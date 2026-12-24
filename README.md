# Lukinn Anatomy Lab
Personal 3D anatomy learning site for Lukinn. Ten atlases with Explore, Learn and Test modes, a Thai homepage, module search and browser-local study progress.

## Run locally
From the repository root, run:
```sh
python -m http.server 8000
```
Open http://localhost:8000/ in a WebGL-capable browser. The folder itself is the static website; no build, paid API, backend or secret is required. The live private ChatGPT Site is hosted separately. Changes here do not automatically deploy there.

## Attribution
Adapted from [SampleSize1 / Anatomy-Atlas](https://github.com/SampleSize1/Anatomy-Atlas) at commit 6130e0def3863b9a6320276419507c207b23158a. The upstream code is MIT; original LICENSE, per-atlas credits, and model licenses are retained. Models are unmodified; see [upstream README](UPSTREAM_README.md) and each atlas's README for Z-Anatomy, BodyParts3D, HuBMAP and applicable Creative Commons attribution/share-alike terms. The personal edition adds the homepage and local progress display, local navigation, and omits sound generation. It is not affiliated with the original creator or a university. Not medical advice.
