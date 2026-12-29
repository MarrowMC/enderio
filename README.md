# Ender IO for Marrow

An unofficial port of [Ender IO](https://github.com/Team-EnderIO/EnderIO) to [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 26.4.1. It is not made or supported by the authors of Ender IO.

The mod was developed inside Marrow. Its full history from there, 89 commits, is on the branch [`marrow-history`](https://github.com/MarrowMC/enderio/tree/marrow-history).

## Build and test

You need a Marrow checkout (or SDK) next to this one and its `marrow` command on your path.

Run the tests directly from a clean checkout:

```sh
marrow test . --sdk ../marrow
```

### Stage upstream assets and data before fusing

This repository only checks in Marrow-specific overrides under `assets/` and `data/` (see [`import.bcfg`](import.bcfg)). The full upstream models, textures, blockstates, language files, recipes, and tags are published separately as `enderio-assets-*.zip` on [GitHub Releases](https://github.com/MarrowMC/enderio/releases/latest). Fusing a bare checkout succeeds, but Minecraft logs missing block model warnings (for example `enderio:block/stirling_generator`).

Before running `marrow fuse`, download the published asset archive and extract both `assets/` and `data/` without overwriting checked-in files (`unzip -n`). Do not commit the extracted files:

```sh
gh release download --repo MarrowMC/enderio --pattern 'enderio-assets-*.zip' --dir ../enderio-assets
unzip -q -n ../enderio-assets/enderio-assets-*.zip 'assets/*' 'data/*' -d .
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.4.1 -o enderio.clot
```

When fusing multiple mods from a shared `mods/` directory, stage each mod's `assets/` and `data/` the same way before running `marrow fuse --compile mods`.

To import from the upstream `enderio-8.2.12-beta.jar` (plus its nested `endercore` and `enderio-modded-conduits` JARs, as listed in [`import.bcfg`](import.bcfg)) instead of using the release archive, run `marrow import-assets` and pass the result with `--merge-clot`:

```sh
marrow import-assets . path/to/enderio-8.2.12-beta.jar \
  --extra-jar path/to/com.enderio.endercore-8.2.12-beta.jar \
  --extra-jar path/to/com.enderio.enderio-modded-conduits-8.2.12-beta.jar \
  -o ../enderio-assets.clot
MARROW_SDK=../marrow marrow fuse --compile . --merge-clot ../enderio-assets.clot --mc 26.4.1 -o enderio.clot
```

## License

The original is Unlicense, with CC0 assets. See [`LICENSE`](LICENSE), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
