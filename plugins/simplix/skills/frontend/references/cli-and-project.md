# The command line tool and the layout of a project

Framework pages: `simplix-react:docs/en/guides/cli-usage.md`, `simplix-react:docs/en/getting-started/installation.md`, `simplix-react:docs/en/core-concepts/extensions.md`.

## Layout

```text
<project>/
  simplix.config.ts          configuration of the command line tool
  packages/                  domain packages: contract, schemas, derived hooks, mocks
  modules/                   feature modules: features/, widgets/, shared/, a manifest, locales
  apps/                      applications that compose modules
```

- A domain package is generated. Its `src/generated/` folder is written again on every run; the files beside it belong to the project and are kept.
- A module is a feature area. `features/` does not import from `widgets/`, and `shared/` imports from neither.

## Commands

| Command | Does | Options a task usually needs |
| --- | --- | --- |
| `simplix-react init <name>` | creates the workspace | `--scope`, `--no-demo`, `--no-i18n`, `--no-auth`, `--no-access`, `--yes` |
| `simplix-react openapi <spec>` | generates domain packages from an API document, a file or a URL | `--domain`, `--entities`, `--output`, `--force`, `--no-http`, `--offline`, `--yes` |
| `simplix-react add-domain <name>` | adds the skeleton of a domain package to fill in by hand | `--no-i18n`, `--yes` |
| `simplix-react add-module <name>` | adds a feature module with its layers | `--no-i18n`, `--yes` |
| `simplix-react scaffold <entity>` | writes the list, form and detail of an entity into a module | `--module`, `--output`, `--native`, `--app` |
| `simplix-react add-app <name>` | adds an application | `--native`, `--yes` |
| `simplix-react init-ui` | initializes `@simplix-react/ui` in the project | `--yes` |
| `simplix-react i18n-codegen` | generates key types from the translation files of the modules | `--watch` |
| `simplix-react validate` | checks packages, contracts, layers, imports and translations | `--fix` |
| `simplix-react meta` | generates domain packages from SimpliX Meta | `--domain`, `--offline`, `--force` |
| `simplix-react meta-diff <domain>` | compares what a domain generates from the API document with what it generates from SimpliX Meta | `--root`, `--package`, `--expect`, `--json` |
| `simplix-react meta-info <entity>` | prints what the committed SimpliX Meta offers a screen over an entity: list, sort, search, filters, actions and fields | |

- `simplix-react validate` ends with exit code 1 when it finds an error, which makes it a check for a pipeline.
- Without `--module`, `scaffold` picks the module only when the project has exactly one.
- A later run of `simplix-react openapi` compares the document with the snapshot of the last run and writes the generated folder again only when something changed. `--force` writes it regardless.
- `simplix-react meta` titles a second surface over an entity by the names SimpliX Meta states for its tag: the label, the plural and the description. A name the tag does not state is left out of the catalog, and the fix is a message key in the backend.
- A command that adds a dependency to a package writes it as `catalog:` when the workspace catalog holds it.
- `scaffold`, `meta-info` and the screen checks read an entity from SimpliX Meta only when its domain is listed under `meta.export` of the document's entry in `simplix.config.ts`. An entity of a domain that is not listed is treated as not served by SimpliX Meta, whatever the snapshot holds.

## Generating from an API document

```ts
import { defineConfig } from "@simplix-react/cli";

export default defineConfig({
  plugins: ["@simplix-react-ext/simplix-boot-cli-plugin"],
  packages: { prefix: "myapp" },
  openapi: [
    {
      spec: "./specs/api.json",
      profile: "simplix-boot",
      domains: {
        iam: ["IAM", "/^Auth.*/"],
        billing: ["Billing"],
      },
    },
  ],
});
```

- `openapi` is a list with one entry per document. `domains` maps a domain name to the tags of the operations that belong to it; a tag is matched exactly, or by a regular expression written between slashes.
- An entry that names a `profile` needs the plugin that registers it listed under `plugins`. Without the plugin the command stops instead of generating code for the wrong conventions.
- An operation whose tag matches no domain goes to a fallback that has no package, and is skipped. Read the summary of the run for skipped operations before assuming an entity is missing from the backend.
- The generated contract is adjusted with `customizeApi`, never by editing the generated folder.

## Starting from nothing

```bash
simplix-react init my-app -y
cd my-app
pnpm install
simplix-react openapi ./specs/api.json -y
simplix-react add-module catalog -y
simplix-react scaffold product --module catalog
simplix-react validate
```
