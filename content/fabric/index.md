---
title: Fabric documentation
description: How to find and read the O'Shaughnessy Lab Fabric documentation for Fabric Compute and Fabric Storage.
icon: i-tabler-books
navigation: false
audience: agents
skill:
  name: fabric-docs
  description: Find and read the O'Shaughnessy Lab Fabric documentation (Fabric Compute, Fabric Storage). Use for any question about Fabric products that no more specific fabric-* skill covers, and to find the page that backs an answer.
---

Every documentation page has a Markdown twin: append `.md` to its URL, or request it with `Accept: text/markdown`. Read the twin; it is the same page without the site around it.

## Find the page

Use whichever of these the environment offers:

1. **Index files.** [`llms.txt`](/llms.txt) lists every page with its description. [`llms-full.txt`](/llms-full.txt) is every page in one file.
2. **MCP server** at [`/mcp`](/mcp), with four tools:
   - `list_documentation_domains`: the products and their sections, with paths. Call it first when you do not know which product a question belongs to.
   - `list_documentation_pages`: pages with title, description, URL and Markdown URL. Narrow with `search` (terms in title, path or description) and `prefix` (a path such as `/docs/fabric/compute`); continue with `offset` from the previous call's `nextOffset`.
   - `search_documentation`: matching sections with an excerpt. Pass `prefix` to search one product.
   - `get_documentation_page`: one page as Markdown, by `path`.
3. **Start pages**, when neither is available: [Fabric Compute guides](/fabric/compute/guides) and the [Fabric Storage overview](/fabric/storage/guides/overview).

## Answer from the pages

- Cite the page URL you used, without `.md`.
- When the pages do not cover a question, say so. Do not supply quotas, regions, prices, endpoints or defaults that no page states.
- MCP results name each page's source: repository, file and the commit it was read at. Quote them when asked where a statement comes from.

More specific skills: `fabric-compute-config` for machine configuration, `fabric-compute-operations` for running clusters with `computectl` and FabricLink, and `fabric-storage-integration` for building on Fabric Storage.
