# Interpreter

## Frotz 2.55

David supplied the Frotz 2.55 source archive (`frotz-2.55.tar.gz`). The source was extracted and the **dumb-terminal interpreter (`dfrotz`) built successfully** in the working environment with the bundled Makefile:

```sh
make dumb
```

The supplied archive initially contained generated `src/common/defs.h` and `hash.h` files with duplicated content. Removing those two generated headers before building allowed the Makefile to regenerate them correctly.

To run Tobor Estate from a terminal:

```sh
dfrotz -m -p tobor.z5
```

To restore a Quetzal checkpoint:

```sh
dfrotz -m -p -L saves/008-tobor-estate-patio-equipped.qzl tobor.z5
```

`-m` disables `MORE` pauses, `-p` selects plain ASCII output, and `-L` loads the named save file.

## Compatibility test

Frotz 2.55 successfully loaded the supplied Tobor Estate Version 5 story file and restored checkpoint 008. The restored state was **On the Patio**, score 25, move 513, carrying a key, crank, jack, and tire iron.

The complete Frotz source archive is not yet stored in this repository. It remains available as the conversation upload. The upstream project is maintained at [David Griffith's Frotz repository](https://gitlab.com/DavidGriffith/frotz).
