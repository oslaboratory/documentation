# Contributing to Lab Documentation

Submit changes as pull requests against `main`. Open an issue first when proposing a new top-level section or a structural reorganization.

## Page structure and routing

Store Markdown pages and navigation metadata under `content/`. Keep `content/` restricted to `.md` files and `.navigation.yml` files; other files belong in `public/` or `data/`.

- Numeric prefixes order directories and pages without appearing in URLs. For example, `content/fabric/compute/1.get-started/02.install-computectl.md` publishes at `/docs/fabric/compute/get-started/install-computectl`.
- Each directory includes a `.navigation.yml` file with `title` and `icon` (for example `i-tabler-rocket`).
- Every page sets `title`, `description`, and `icon` in YAML frontmatter. Optional fields include `navigation` (`false` hides the page from navigation while keeping its route live, or `{ title, icon }` overrides its sidebar entry), `links` (action buttons in the page header), and `draft: true` (omits the page from routes, navigation, search, sitemap, `llms.txt`, and MCP).
- Omit level-1 headings (`#`) from page bodies because the page header renders `title` from frontmatter. Start page sections at `##` and descend one heading level at a time.

## Links, anchors, components, and icons

- Write root-relative internal links without the `/docs` prefix, such as `/fabric/compute/get-started`. The parser adds `/docs` for registered documentation routes.
- Comark nests heading ids under their parent section. For example, `### Socket isolation` under `## FabricLink and KubeSpan` receives `#fabriclink-and-kubespan-socket-isolation`. Keep heading-derived anchors without custom explicit ids, and target the full nested id in links.
- Use Nuxt UI prose components (`::note`, `::tip`, `::warning`, `::caution`, `::callout`, `::steps`, `::field-group`, `::card`, `::card-group`, `::collapsible`, `::code-group`, `::kbd`). Close each block component with the same number of colons that opened it. The renderer strips `script`, `iframe`, `embed`, `form`, `base`, `meta`, `link`, and `style` elements and rejects `data:` images.
- Pick icons from the bundled `tabler`, `simple-icons`, and `vscode-icons` collections. The site resolves icons offline from those bundles without querying the Iconify API.
- Write diagrams in Mermaid and include an accessible title and description (`accTitle` and `accDescr`). Omit raw SVG.
- Show plain commands in shell blocks without shell scripting control flow.
- Keep tracked files printable US ASCII with LF line endings.

## Image Factory hardware profiles

`data/fabric/compute/hardware-profiles/` holds structured YAML files that define Image Factory presets. Keep non-YAML files out of `data/`.

`_groups.yaml` lists the display groups in order:

- `id`: group identifier referenced by profiles.
- `label`: display name.
- `order`: 1-based display position.

Each `<id>.yaml` file defines one hardware profile:

- `id`: profile identifier matching the filename without `.yaml`.
- `group`: a group `id` from `_groups.yaml`.
- `order`: 1-based position within the group.
- `label` and `summary`: display name and one-line description.
- `hardwareNote` (optional): hardware prerequisites or required machine configuration.
- `docPath` (optional): root-relative link (without `/docs`) to the matching guide.
- `target`, `platform`, `arch`: Image Factory target, platform (such as `metal`), and CPU architecture (`amd64` or `arm64`).
- `secureBoot`: boolean indicating whether the preset builds Secure Boot media.
- `bootloader`: `auto`, `sd-boot`, `grub`, or `dual-boot`.
- `extraKernelArgs`: list of kernel arguments added to the image.
- `extensionPreferences`: ordered list of extension requirement groups. Each inner list is a priority-ordered set of candidate extension names resolved against the live extension catalog.

To add a profile, create `<id>.yaml`, assign a `group` from `_groups.yaml`, and choose the next unused `order` in that group.

## Static files

Put downloadable manifests, Kustomize overlays, and other raw assets under `public/fabric/compute/`. The console serves files under `public/` verbatim at `/docs/...` with `X-Content-Type-Options: nosniff` and a sandboxing `Content-Security-Policy`.

## Commits and pull requests

- Write commit subjects in [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) format (for example `docs(compute): document release channels`). Keep commit messages printable US ASCII, cap headers at 180 characters, and keep ticket identifiers out of the header. Put Linear issue references (`Closes`, `Part of`, `Related to`) in the commit body or pull request body.
- Set `git config user.email` to your `@osv.engineering` address or your GitHub `@users.noreply.github.com` address. Enable "Keep my email addresses private" in [GitHub email settings](https://github.com/settings/emails) so web actions such as branch updates use your noreply address.
- Sign commits with GPG under your own identity.
- State what changed and why in the pull request description. Resolve all review threads before merging.
