# documentation

Central Fabric documentation, authored in the Nuxt Content folder layout. The platform docs layer reads `content/` at runtime and serves it under `/docs`.

## Layout

```
content/fabric/storage/
  1.guides/            # /fabric/storage/guides/*
    .navigation.yml
    1.overview.md
    2.quickstart.md
    3.concepts.md
    4.security.md
    5.reliability.md
  2.api/               # /fabric/storage/api
    .navigation.yml
    1.index.md
```

- Numeric prefixes order pages and folders; they are not part of the URL.
- `.navigation.yml` sets each section's `title` and `icon` (`i-tabler-*`).
- Every page has frontmatter with `title`, `description`, and `icon`, plus `navigation` and `links` where needed. Page bodies have no H1; the title comes from frontmatter.
- Internal links are root-relative without the `/docs` prefix, e.g. `/fabric/storage/guides/quickstart`. Links into Fabric Compute use `/fabric/compute/...`; that documentation lives in the `oslaboratory/compute` repository.
- Use Nuxt UI prose components (`::note`, `::tip`, `::warning`, `::caution`, `::callout`, `::steps`, `::field-group`). Custom components are not available.
- The Storage API page carries the API descriptor: version and base URL in the page, and the OpenAPI description as a frontmatter `links` entry.
