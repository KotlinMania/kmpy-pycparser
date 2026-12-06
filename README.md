# kmpy-pycparser

Kotlin Multiplatform transliteration scaffold for [pycparser `v3.12`][upstream].

- **Upstream archive**: `pycparser-3.12.tar.gz`
- **SHA-256**: `f03387877eab82ce01bbdfd0ba7252ee55a90b1c708d5129e2ce915475cf1db6`
- **License**: `BSD-3-Clause`
- **Kotlin namespace**: `io.github.kotlinmania.pycparser`
- **Package source root**: `tmp/pycparser-3.12/pycparser/` (7 package `.py` modules)
- **Upstream source inventory (excl. tests/docs)**: 8 `.py`, 130 `.c`/`.h`
- **Sibling `kmpy-*` dependencies**: none (zero-dependency leaf)

## Transliteration & Verification

```sh
./scripts/regenerate-python.sh
./scripts/regenerate-python.sh --check
./gradlew test
./gradlew build
```

[upstream]: https://github.com/eliben/pycparser
