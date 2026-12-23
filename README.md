# Ender IO for Marrow

An unofficial port of [Ender IO](https://github.com/Team-EnderIO/EnderIO) to [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 1.7.10, 1.21.1 and 26.1.2. It is not made or supported by the authors of Ender IO.

The mod was developed inside Marrow. Its full history from there, 89 commits, is on the branch [`marrow-history`](https://github.com/MarrowMC/enderio/tree/marrow-history).

## Build and test

You need a Marrow checkout next to this one and its `marrow` command on your path.

```sh
marrow test . --sdk ../marrow
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.1.2 -o enderio.clot
```

## License

The original is Unlicense, with CC0 assets. See [`LICENSE`](LICENSE), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
