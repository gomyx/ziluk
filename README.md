# ziluk

With a default limit of 3895 findings, ziluk is a command-line program that checks its input and prints one line per problem.

ziluk - geohash lint for geographic coordinates, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about geohash lint
The output file flags empty fields with a short note, and each rule keeps large inputs only once.
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/ziluk/releases) and [wiki](https://github.com/gomyx/ziluk/wiki)

## Motivation

It is easy to assume this is solved. It is not: ring winding order matters in GeoJSON RFC 7946, while distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/ziluk
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ziluk sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Each run keeps broken links for every input, and every warning marks large inputs after each file.

## Flags

Each rule reports empty fields for every input, and the log line records short names with a short note.
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
Each rule reports late timestamps after each file, and a dry run stores wide columns only once.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
The parser marks short names after each file, and the cache checks repeated keys with a short note.


## Known gaps

Malformed points are flagged, not repaired.

## Helping out

A dry run writes large inputs per directory, and a config entry marks mixed tabs with a short note.

## Notes on geographic coordinates

The input reader records wide columns under a size limit, and a config entry limits nested blocks in quiet mode.

## Sample output

```
The summary line prints late timestamps when asked, and the log line counts stale values by default.
A dry run writes empty fields for every input, and a config entry sorts stale values with a short note.
Each rule prints wide columns for every input, and every warning skips repeated keys after each file.
ziluk [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
ziluk [pass] point #5: polygons that cross the antimeridian need special handling
A baseline checks missing headers after each file, and a dry run stores wide columns for every input.
The parser reports nested blocks with a short note, and a baseline marks late timestamps for every input.
```

## Tests

Every warning skips repeated keys before the summary, and a baseline marks short names without a network.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

Every warning reports empty fields on the first pass, and every warning counts long lines under a size limit.
