# Kernwood cores

The signed index of language cores for [Kernwood](https://github.com/RichardSpinola/kernwood), served
with GitHub Pages at `https://richardspinola.github.io/kernwood-cores/`. The app reads `index.toml`,
checks its signature (`index.toml.sig`) and the signature of each core manifest against the
publisher key compiled into the app, and then downloads the parts each manifest lists, checking
every SHA-256.

- `index.toml`, `index.toml.sig`: the list of cores.
- `<core id>/<version>/core.toml`, `core.toml.sig`: one signed manifest per core version.
- `files/`: parts that no one else serves as single files (java-debug, Lombok), and a mirror of
  jdtls, whose download server is too slow (the same file, with the same SHA-256). Everything else
  (JDK, Maven, Gradle) is downloaded from its own project.

Files here are made by `tools/make-core-index.py` in the Kernwood repository; do not edit them by
hand, or the signatures stop matching.

## Licenses

The manifests are under the MPL-2.0 (`LICENSE`), like Kernwood. The files in `files/` keep their own
licenses:

- java-debug (Microsoft Java Debug Server plugin), Eclipse Public License 1.0,
  source at https://github.com/microsoft/java-debug: `licenses/java-debug-EPL-1.0.txt`.
- Lombok, MIT, Copyright (C) 2009-2021 The Project Lombok Authors, https://projectlombok.org:
  `licenses/lombok-LICENSE.txt`.
- Eclipse JDT Language Server (jdtls) 1.63.0, Eclipse Public License 2.0, unchanged copy of
  https://download.eclipse.org/jdtls/milestones/1.63.0/jdt-language-server-1.63.0-202610191322.tar.gz,
  source at https://github.com/eclipse-jdtls/eclipse.jdt.ls/tree/v1.63.0:
  `licenses/jdtls-EPL-2.0.txt`.
