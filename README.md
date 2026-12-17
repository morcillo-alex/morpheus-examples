# Morpheus examples

Downloadable example projects for the Morpheus IDE. The IDE reads
`catalog-remote.json` from this repo's releases, downloads an archive, checks
its SHA-256 and unpacks it into your user data folder.

Each release (`examples-v<version>`) holds the catalog and one `<id>.tar.gz`
per example. The archives are made by `tools/pack-examples` in the Morpheus
repo; nothing here is edited by hand.
