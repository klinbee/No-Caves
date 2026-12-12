## Architecture

Since multiple editions with overlapping code are maintained, the code is split into two datapacks in `src/`. The editions are build by `build.py`. Mod versions are build with the files of `wrapper/` and metadata provided by `meta.yaml`.

To build use Beet (Python 3.14+ required):
```sh
pip install -r requirements.txt
beet build
```
All datapack and mod artifacts are to be found in `build/`.

## Compatability

### Tectonic

Minecraft Version | Tectonic Version | Files
----------------- | ---------------- | -----
1.20 - 1.21.4     | 2.2.2 - 2.4.2    | `overworld/caves`, `overworld/underground_river/total`, `overworld_large_biomes/underground_river/total`
1.21.5 - 26.2     | 3.0.0 - 3.0.25   |  `caves`, `cave/noodle`, `lava_tunnel/total`, `underground_river/total`
26.3+             | 3.0.29+          | `__constants/underground_rivers`, `cave/noodle`, `lava_tunnel/total`, `underground_river/parameters`, `underground_river/total`, `caves`