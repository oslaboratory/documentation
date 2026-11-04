# documentation

Central Fabric documentation, authored in the Nuxt Content folder layout. The platform docs layer reads `content/` at runtime and serves it under `/docs`.

## Layout

```
content/fabric/
  index.md             # /fabric, for agents only: the fabric-docs skill
  storage/
    .navigation.yml    # the fabric-storage skill, every page below
    index.md           # /fabric/storage, the skill's SKILL.md
    1.guides/          # /fabric/storage/guides/*
      .navigation.yml
      1.overview.md
      2.quickstart.md
      3.concepts.md
      4.security.md
      5.reliability.md
    2.api/             # /fabric/storage/api
      .navigation.yml
      1.index.md
```

- Numeric prefixes order pages and folders; they are not part of the URL.
- `.navigation.yml` sets each section's `title` and `icon` (`i-tabler-*`).
- Every page has frontmatter with `title`, `description`, and `icon`, plus `navigation` and `links` where needed. Page bodies have no H1; the title comes from frontmatter.
- Internal links are root-relative without the `/docs` prefix, e.g. `/fabric/storage/guides/quickstart`. Links into Fabric Compute use `/fabric/compute/...`; that documentation lives in the `oslaboratory/compute` repository.
- Use Nuxt UI prose components (`::note`, `::tip`, `::warning`, `::caution`, `::callout`, `::steps`, `::field-group`). The only other component is `::audience`, below.
- The Storage API page carries the API descriptor: version and base URL in the page, and the OpenAPI description as a frontmatter `links` entry.
- `audience: agents` or `audience: humans` in frontmatter limits a page to one reader, and an `::audience{for="agents"}` block limits part of a page. Agents read the Markdown twins, the MCP server and the skills; humans read the site. Without either, a page is for both.
- A top-level `skill` key in a page's frontmatter or a directory's `.navigation.yml` publishes that page or directory as an agent skill at `/.well-known/skills/<name>/`. Its `name` and `description` follow the [Agent Skills](https://agentskills.io/specification) rules, and `include` and `exclude` take published paths such as `/docs/fabric/storage/**`. The platform docs layer README describes the format.
- Skills follow products. Each product directory's `.navigation.yml` declares one skill over every page below it, and its `index.md` is the skill's entry page: it routes to the other pages and carries the product's agent instructions. Instructions for one topic stay in an audience block on that topic's page.
