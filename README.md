> **Archived fork snapshot.** This repository is retained for historical reference and is not the active Classinus Frontend source. See the canonical repository: [https://github.com/granink/classinus-frontend](https://github.com/granink/classinus-frontend).

![Classinus](public/logo-classinus.webp)

# Classinus: Frontend

[English version] · [Français](README.fr.md)

The frontend repository for **[Classinus](https://classinus.com)**. It contains the AI assistant and workspace interface, available on the web and as installable applications.

The same interface foundation powers the browser experience, Android and iOS apps, and the Windows desktop app.

[Official website](https://classinus.com) · [Backend repository](https://github.com/granink/classinus-backend) · [Français](README.fr.md)

## What's included

- **AI assistant:** conversations, model selection, and connected tools.
- **Personal workspace:** file library, notes, history, and personalization.
- **Media:** previews for documents, images, audio, video, and interactive content.
- **Connections:** integrations with external services and MCP servers.
- **Installable apps:** Android and iOS with Capacitor, Windows with Electron.

## Technology stack

Next.js 14 · React 18 · TypeScript · Tailwind CSS · Supabase JS · Capacitor 8 · Electron

## Run locally

Requirements: Node.js and npm.

```bash
npm install
```

Copy `.env.local.example` to `.env.local`, then fill in the required values:

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | Classinus API URL |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public Supabase anon key |
| `NEXT_PUBLIC_APP_URL` | Frontend URL |

Start the development server:

```bash
npm run dev
```

The app will be available at `http://localhost:3000`. The backend must be reachable at the address configured in `NEXT_PUBLIC_API_URL`.

## Installing Classinus on phones (PWA)

The APK app is no longer offered. On Android and iPhone, Classinus is installed from the browser. The draggable floating button (`components/BoutonFlottantTelecharger.tsx`) and the sidebar button (`components/BoutonInstaller.tsx`) open the phone's install dialog, or the steps panel when there is none (`components/PanneauInstallation.tsx`). On that panel, "I can't install it" permanently hides the floating button on that phone; the sidebar button stays. The shared state lives in `lib/installationWeb.ts`, which deliberately never calls `preventDefault()` on the install offer, so Chrome keeps its own banner. None of this applies on desktop or in a native app.

## Useful commands

| Command | Purpose |
|---|---|
| `npm run dev` | Start the local development server |
| `npm run build` | Build the production web app |
| `npm start` | Serve the web build |
| `npm run build:capacitor` | Create the static build and sync Capacitor |
| `npm run build:capacitor:test` | Build Capacitor for the configured test environment |
| `npm run test:composants-natifs` | Check native components |
| `npm run test:couleurs-theme` | Check theme colors |

The build script also runs the checks configured in `prebuild`.

## Documentation

Full documentation index: [English](docs/README.md) · [Français](docs/README.fr.md).


| Guide | What it covers |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) · [Français](docs/ARCHITECTURE.fr.md) | Frontend responsibilities, code organization, and backend communication |
| [Development](docs/DEVELOPPEMENT.md) · [Français](docs/DEVELOPPEMENT.fr.md) | Setup, configuration, commands, and tests |
| [Platforms](docs/PLATEFORMES.md) · [Français](docs/PLATEFORMES.fr.md) | Web, Android, iOS, and Windows |
| [Technical code map](docs/CARTOGRAPHIE_TECHNIQUE.md) · [Français](docs/CARTOGRAPHIE_TECHNIQUE.fr.md) | Where to find code by feature |
| [Windows app publishing](docs/appli-pc-mise-a-jour-et-publication.md) · [Français](docs/appli-pc-mise-a-jour-et-publication.fr.md) | Build and update the Windows app |
| [Store submission tracking](docs/soumission-stores.md) · [Français](docs/soumission-stores.fr.md) | Mobile release checklist, to be revalidated before submission |
| [Bambara voice mode](docs/VOIX_BAMBARA.md) | microphone, Soloni, AI, Gemini voice chain, and the "Bambara or other" question |

## Related repositories

- **Frontend, this repository:** [granink/classinus-frontend](https://github.com/granink/classinus-frontend)
- **Backend API:** [granink/classinus-backend](https://github.com/granink/classinus-backend)

Implementation details belong in `docs/` or next to the relevant code. This README is the project's entry point.

## Place in the Classinus ecosystem

State on 7 December 2026. All repositories listed here are under `github.com/granink`. Some code and workflows still use the former owner name `petitboura`; GitHub redirects those addresses to `granink` (checked on 7 December 2026). Only what is written in the repositories is stated here: where a role or a link is not documented, the table says so.

**This repository:** Historical fork of `classinus-frontend`. Its current use is not documented.

| Repository | Role | Links with the others |
|---|---|---|
| `classinus-frontend` | The Classinus interface (Next.js 14, React 18, TypeScript). The same code base is used for the website, the Android and iOS apps (Capacitor) and the Windows app (Electron). | Calls `classinus-backend` (variable `NEXT_PUBLIC_API_URL`) and Supabase. Its workflow `ota.yml` publishes the Android over-the-air updates in `classinus-updates` on each push to `main`. Its workflow `publier-pc.yml` publishes the Windows installers in `classinus-updates-pc` when a `pc-vX.Y.Z` tag is pushed, and fetches `class-tech` to embed the phone relay in the installer. |
| `classinus-backend` | The FastAPI API behind Classinus: AI engines, tools, document processing and MCP services. It also contains the sealed-box service (`boites_service`) used for code execution and the browser tool. | Used by `classinus-frontend`, by `maame-frontend` and by `thonny-classinus`. The Thonny-specific instructions given to the AI live here, in `core/consignes_thonny.txt`. |
| `classinus-mobile` | Historical reference: the original native Android (Kotlin) and iOS (Swift) projects. Most capabilities were migrated to Capacitor plugins in `classinus-frontend` (status recorded on 26 August 2026). The code does not prove that a feature is deployed today. | Its capabilities now live mostly in `classinus-frontend`. |
| `classinus-updates` | Serves the over-the-air updates of the Android app: a `latest.json` file and one `bundle.zip` release per version. It contains no source code. | Filled automatically by the workflow `ota.yml` of `classinus-frontend`. Independent from `classinus-updates-pc`. Nothing is edited by hand here. |
| `classinus-updates-pc` | Hosts the Windows installers of the Classinus PC app (`Classinus-Setup-X.Y.Z.exe`) and the description files read by electron-updater. It contains no source code. | Filled automatically by the workflow `publier-pc.yml` of `classinus-frontend`. Independent from `classinus-updates`. Nothing is edited by hand here. |
| `thonny-classinus` | A Thonny plugin that adds a Classinus panel to the right of the editor, so a student can ask Classinus about their code and errors. | Talks to the Classinus server (`CLASSINUS_BACKEND_URL`) and to the sign-in service (`CLASSINUS_SUPABASE_URL`). The server adds the Thonny instructions itself (`core/consignes_thonny.txt` in `classinus-backend`). |
| `class-tech` | Intelligent technical diagnostics, starting with phones and then PCs, powered by an AI model. Its README states that the repository is under construction. | The workflow `publier-pc.yml` of `classinus-frontend` fetches this repository and runs its `relais/construire_exe.py` script to embed the phone relay in the Windows installer. Its other links with Classinus are not documented yet. |
| `maame-frontend` | Maame, a voice assistant in Bambara (installable web app) served at maame.classinus.com. It was split from `classinus-frontend` on 6 December 2026. | Uses `classinus-backend` and the Supabase project of Classinus. Its chat components are copies of those of `classinus-frontend`, so a fix made there does not arrive here by itself. |
| classinus-docs (private) | Private repository for the internal documentation of Classinus: work registers, session notes, archived originals and the migration inventory. Not readable by the public. | Receives the internal documents moved out of the repositories above. |
| classinus-update (without the final s) | A fork of `classinus-updates`. Its role is not documented. | Unknown. |
| the four `-ancien-fork` repositories | Forks of `classinus-backend`, `classinus-frontend`, `classinus-updates` and `thonny-classinus`, described in the migration inventory as historical snapshots. Their current use is not documented. | Unknown. |

