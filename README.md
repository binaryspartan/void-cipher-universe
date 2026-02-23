# void-cipher-universe

Canonical shared documents for the Void Cipher universe. This repository is the single source of truth for world-building and style — used as a git submodule across all Void Cipher editor repositories.

## Contents

- `world_bible.md` — lore, terminology, proper nouns, cosmology, factions
- `style_guide.md` — voice, tone, stylistic conventions, punctuation rules

## Usage

This repo is embedded as a submodule at `docs/universe/` in:

- [void-cipher-line-editor](https://github.com/binaryspartan/void-cipher-line-editor)
- [void-cipher-copyeditor](https://github.com/binaryspartan/void-cipher-copyeditor)

To update submodules in dependent repos after changes here:

```bash
git submodule update --remote docs/universe
```
