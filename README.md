# brain-cognee

A [togo](https://github.com/togo-framework/togo) plugin that mirrors the
[CaBrain](https://github.com/togo-framework/brain) memory organ into a
[Cognee](https://github.com/topoteretes/cognee) knowledge graph — entity/relationship
extraction and graph enrichment behind the brain's recall pipeline.

Part of the CaBrain plugin family: [`brain`](https://github.com/togo-framework/brain) ·
`brain-cognee` · [`brain-tei`](https://github.com/togo-framework/brain-tei) ·
[`cache-redis`](https://github.com/togo-framework/cache-redis).

## Config (env)

| var | meaning |
|---|---|
| `COGNEE_API_URL` | base URL of the Cognee service |
| `COGNEE_ADMIN_EMAIL` / `COGNEE_API_TOKEN` | Cognee admin login (never commit real values) |

> Dev note: `go.mod` carries `replace github.com/togo-framework/brain => ../brain`
> for monorepo builds; drop it (and pin a published `brain` version) when consuming
> the plugin standalone.
