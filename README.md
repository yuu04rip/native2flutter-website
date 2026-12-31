# Native2Flutter Website

The official website for Native2Flutter, an IntelliJ plugin that helps developers inspect Android Kotlin projects and plan their migration to Flutter. The site covers the plugin's features, Community and Pro plans, workflow, documentation, release notes, privacy notice, and frequently asked questions.

**Live site:** [yuu04rip.github.io/native2flutter-website](https://yuu04rip.github.io/native2flutter-website/)

## Pages

Astro generates the routes from `src/pages/`:

- `/` — product overview
- `/features/` — capabilities and plugin screenshot preview
- `/how-it-works/` — migration workflow
- `/pricing/` — plan comparison and licensing details
- `/documentation/` — quick start, feature matrix, limitations, and troubleshooting
- `/faq/` — frequently asked questions
- `/changelog/` — release notes
- `/privacy/` — website privacy notice
- `/about/` — about Native2Flutter

The deployed site uses the `/native2flutter-website` base path, configured in `astro.config.mjs`. Keep internal links and asset URLs compatible with this base path.

## Requirements

- Node.js `>=22.23.4` (see `package.json`)
- npm

## Development

Install dependencies from the repository root:

```sh
npm install
```

Start the local development server in the background:

```sh
npm run astro -- dev --background
```

The site is served at `http://localhost:4321/native2flutter-website/`. Manage the background server with:

```sh
npm run astro -- dev status
npm run astro -- dev logs
npm run astro -- dev stop
```

## Build and preview

```sh
npm run build
npm run preview
```

The production site is generated in `dist/`; `npm run preview` serves that build locally.

## Repository structure

```text
src/
├── components/  Reusable page sections, navigation, and plugin preview
├── layouts/     Shared page layout
├── pages/       Astro routes
└── styles/      Global styles and theme tokens
public/          Static assets, including plugin screenshots
```

The website is built with Astro and uses no UI framework dependency. Official plugin documents, including the user guide, changelog, privacy notice, EULA, license, and third-party notices, are linked from the documentation page and hosted in the [Native2Flutter repository](https://github.com/yuu04rip/Native2Flutter).

For Astro reference material, see the [Astro documentation](https://docs.astro.build).
