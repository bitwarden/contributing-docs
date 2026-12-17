# Bitwarden Contributing Docs

This repository contains the code for the
[Bitwarden contributing docs](https://contributing.bitwarden.com/) site. The site is built using
[Docusaurus](https://docusaurus.io/) which is a static website generator. The latest version of the
documentation is available at https://contributing.bitwarden.com/.

## Install

This repository uses [pnpm](https://pnpm.io), pinned in `package.json` through the `packageManager`
field. [Corepack](https://github.com/nodejs/corepack) activates that exact pnpm version and verifies
its integrity hash. Corepack ships with Node.js up to v24; on Node.js 25 and later, install it first
with `npm install -g corepack`.

1. Enable Corepack and activate the pinned pnpm version:

   ```bash
   corepack enable
   corepack prepare pnpm@12.21.0+sha512.66fd8278ee28935ce951792d34367ff3af5c432a2756445823029533835b8da529bbe0be5130afd56ed0713fb8789e47bad82d93bd5ae2fe54b15562d6276ef0 --activate
   ```

2. Install dependencies:

   ```bash
   pnpm install --frozen-lockfile
   ```

Dependency install scripts are blocked unless approved in `pnpm-workspace.yaml` under `allowBuilds`.

## Local development

```bash
pnpm start
```

This command starts a local development server and opens up a browser window. Most changes are
reflected live without having to restart the server.

### SSL

By default, `pnpm start` will attempt to start your local instance with SSL enabled using
certificates referenced in your local dotfile (`.env`).

- copy the provided `.env.example` to `.env` and update the values as needed
- (requires [OpenSSL](https://www.openssl.org/)) Generate your self-signed certs with
  `pnpm run setup:ssl` and follow the instructions.
  - Alternatively use [mkcert](https://github.com/FiloSottile/mkcert) to
    [generate and add certs to your trust store](https://docusaurus.io/docs/cli#enabling-https)
- run `pnpm start`!

If the script fails to find your `.env` or the required values within, docusaurus will start
normally without SSL.

If you need to explicitly develop without SSL, simply delete your `.env` file or use the command
`pnpm run start:insecure` instead.

## Build

```bash
pnpm run build
```

This command generates static content into the `build` directory and can be served using any static
contents hosting service.

## Writing

The documentation is written in Markdown and can be found in the `docs` directory. The `docs`
directory consists of three sections:

- Getting started - instructions on how to build and run the different projects.
- Contribute - information on how to contribute to the project.
- Architecture - high-level architecture documentation.

### Style guide

Please follow the following (very brief) style guide:

- Use numbered paragraphs for all instructions or procedures. Start each paragraph with a verb
  (“click”, “type”, “restart”, etc).
- Use code blocks for all commands. Don't write them in-line.
- Avoid long paragraphs - this documentation should be to-the-point and instructional.

### Spellchecker

We use `cspell` for spellchecking. It will run as a pre-commit hook and in the CI pipeline.
Spellchecking ignores single and multi-line code snippets. If required, you can add custom words
(e.g. proper nouns and technical terms) to `custom-words.txt`.

### Conditional content

The Contributing Docs site is used both for internal and external contributors. To this end we've
facilitated a mean to conditionally show content for either group. This is primarily to keep the
external docs simple.

As an end user you can switch the mode using the dropdown in the navigation bar. This will persist
across sessions.

![Context switcher](.github/dropdown.png)

In order to write content that targets different context please use the `<Community>` and
`<Bitwarden>` tags as demonstrated below.

```md
<Community>

This content is shown only to community contributors.

</Community>

<Bitwarden>

This content is shown only to bitwarden contributors.

</Bitwarden>
```

The technical implementation uses a custom context called `devMode` which is persisted to local
storage, and is exposed as a dropdown in the navigation bar.

It's also possible to conditionally hide pages from the navigation using `frontMatter`. This is
easiest done using the `access` property, which can be either `community` or `bitwarden`.

```yml
---
sidebar_custom_props:
  access: bitwarden
---
```

Frontmatter on a folder's index doc (`index.md` or `index.mdx`) also applies to the sidebar category
that folder generates, so the `access` restriction covers the whole category without a
`_category_.yml`.

# License

Documentation (`docs` folder) is [Creative Commons BY-NC-ND licensed](./LICENSE_CC.txt).

Code is [GPL licensed](./LICENSE_GPL.txt).
