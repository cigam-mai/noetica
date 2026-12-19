# Tobor Estate

A working archive for David Alan Hoag's Inform/Z-machine adventure game, its interpreter source, and saved-game checkpoints.

## Contents

- `game/tobor.z5` — Z-machine Version 5 story file (Release 1, serial `031017`), 106,496 bytes.
- `interpreter/frotz-2.55.tar.gz` — Frotz 2.55 source archive, 444,588 bytes.
- `saves/` — Quetzal save checkpoints, including the original progression through checkpoint 008 and later experimental checkpoints.
- `SHA256SUMS` — recorded SHA-256 checksums for the archived files.

## Recovery

The archive is on the `tobor-estate-archive` branch of the Noetica repository.

Frotz 2.55's dumb-terminal interpreter (`dfrotz`) was previously built successfully from the supplied source archive. The following commands were used in that working environment:

```sh
make dumb
dfrotz -m -p tobor.z5
```

To restore the established checkpoint 008:

```sh
dfrotz -m -p -L saves/008-tobor-estate-patio-equipped.qzl tobor.z5
```

That restore was previously confirmed as **On the Patio**, score 25, move 513, carrying a key, crank, jack, and tire iron.

## Checkpoint status

- `008-tobor-estate-patio-equipped.qzl` — established recovery checkpoint; previously restored successfully.
- `019-tobor-estate-lawn-football.qzl` — later checkpoint present in this archive; its restoration has not yet been independently verified.

A file's presence in GitHub does not, by itself, prove that its contents have been restored successfully by Frotz. Verify file integrity against `SHA256SUMS` after downloading, then test the intended save with the interpreter.

## Integrity

Keep the original game and save files unchanged. Do not describe a binary as verified unless its downloaded byte size and SHA-256 match the recorded values.
