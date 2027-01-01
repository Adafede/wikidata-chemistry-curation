# Curating chemistry in Wikidata

This ebook explains how the chemistry in Wikidata can be curated. I hope others find it useful.
If you like this project, please "star" it. If you want to contribute,
checkout the [CONTRIBUTING.md](CONTRIBUTING.md).

The [LICENSE.md](LICENSE.md) file contains information about the various
licenses for this repository.

## Building

The `*.i.md` files and the queries in `sparql/` are the sources; `docs/` is generated from them. To run the queries
against Wikidata and rebuild the book:

```shell
make -C sparql
make
```

`make test` checks the build scripts on small inputs, without sending queries. See [CONTRIBUTING.md](CONTRIBUTING.md)
for the requirements and the Markdown extensions.

## Authors

* Egon Willighagen
