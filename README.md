# documentation

Central Fabric documentation, authored in the Nuxt Content folder layout. The platform docs layer reads `content/` and `data/` at runtime and serves the pages under `/docs`.

## Scope

This repository holds the hand-authored Fabric Storage and Fabric Compute guides, the Compute reference landing pages, and the structured Image Factory hardware profiles. Code-generated Compute references (CLI, configuration schemas, kernel parameters, Protobuf API, extensions, drivers, Image Factory configuration, and the Nix reference) are produced from source and live in `oslaboratory/compute`, where their generators run.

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

content/fabric/compute/
  .navigation.yml
  1.get-started/       # /fabric/compute/get-started/*
  2.installation/      # /fabric/compute/installation/*
  3.configure/         # /fabric/compute/configure/*
  4.networking/        # /fabric/compute/networking/*
  5.operate/           # /fabric/compute/operate/*
  6.security/          # /fabric/compute/security/*
  7.sovereignty/       # /fabric/compute/sovereignty/*
  8.extend/            # /fabric/compute/extend/*
  9.reference/         # /fabric/compute/reference/*
    .navigation.yml
    00.index.md        # reference landing page
    09.glossary.md
    10.computeconfig.md
    11.document-map.md

data/fabric/compute/hardware-profiles/
  _groups.yaml         # ordered profile groups
  <id>.yaml            # one Image Factory hardware profile per file
```

- Numeric prefixes order pages and folders; they are not part of the URL.
- `.navigation.yml` sets each section's `title` and `icon` (`i-tabler-*`).
- Every page has frontmatter with `title`, `description`, and `icon`, plus `navigation` and `links` where needed. Page bodies have no H1; the title comes from frontmatter.
- Internal links are root-relative without the `/docs` prefix, e.g. `/fabric/storage/guides/quickstart` or `/fabric/compute/get-started`.
- Use Nuxt UI prose components (`::note`, `::tip`, `::warning`, `::caution`, `::callout`, `::steps`, `::field-group`). Custom components are not available.
- The Storage API page carries the API descriptor: version and base URL in the page, and the OpenAPI description as a frontmatter `links` entry.

## Compute reference pages

`content/fabric/compute/9.reference/` holds only the hand-authored reference pages: the landing page, the glossary, the `computeconfig` client configuration reference, and the configuration document map. The generated reference pages live under `9.reference/` in `oslaboratory/compute` and are served beside these pages. Do not copy generated pages into this repository; change the generator or its source in `oslaboratory/compute` instead.

## Image Factory hardware profiles

Each file in `data/fabric/compute/hardware-profiles/` describes one Image Factory preset: a hardware target with the platform, architecture, boot settings, kernel arguments, and extensions the Image Factory selects for it. `_groups.yaml` lists the groups the Image Factory shows, in display order.

Group fields in `_groups.yaml`:

- `id`: group identifier that profiles reference.
- `label`: display name.
- `order`: 1-based position among the groups.

Profile fields:

- `id`: profile identifier; equals the file name without `.yaml`.
- `group`: the `id` of a group in `_groups.yaml`.
- `order`: 1-based position within the group.
- `label` and `summary`: display name and one-line description.
- `hardwareNote` (optional): hardware prerequisites or required machine configuration.
- `docPath` (optional): root-relative link to the guide for this hardware.
- `target`, `platform`, `arch`: Image Factory target, platform (for example `metal`), and CPU architecture (`amd64` or `arm64`).
- `secureBoot`: whether the profile builds Secure Boot media.
- `bootloader`: `auto`, `sd-boot`, `grub`, or `dual-boot`.
- `extraKernelArgs`: kernel arguments added to the image.
- `extensionPreferences`: ordered list of extension alternatives. Each inner list is a priority-ordered set of candidate extension names, resolved against the live extension catalog.

Add a profile by creating `<id>.yaml` with a `group` from `_groups.yaml` and the next free `order` in that group. Keep files printable US ASCII with LF line endings.
