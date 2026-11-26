<p align="center"><strong>English</strong> | <a href="README.md">Português (Brasil)</a></p>

# Mapa dos Ipês — Goiânia

> **Citizen Science · Geospatial Data · Urban Ecology**

**[Open application](https://mapa-dos-ipes.vercel.app)** · [Architecture](docs/ARQUITETURA.md) · [Scientific documentation](docs/PESQUISA.md) · [Sentinel-2 exploration](research/README.md)

## Overview

Mapa dos Ipês is a citizen-science MVP for mapping urban ipê trees, recording photographic observations, exploring the city on a map and building a flowering history. Records are moderated before publication.

A **tree** is a persistent entity; each **observation** is a temporal event. Approval for public display does not itself constitute botanical or scientific validation.

## Visual presentation

![Existing application presentation image](public/og.png)

The project combines participatory mapping with recording and reviewing botanical observations. The photographs below are **illustrative species-guide references**, not observations submitted by Goiânia residents or evidence of current flowering. Credits and individual licenses are in [Visual sources](docs/guia/FONTES_VISUAIS.md) and [Licenses](docs/guia/LICENCAS.md).

| Yellow ipê — flower | Pink ipê — flower | Purple ipê — flower |
|:--:|:--:|:--:|
| ![Yellow ipê reference photograph](public/guia/amarelo-flor.webp) | ![Pink ipê reference photograph](public/guia/rosa-flor.webp) | ![Purple ipê reference photograph](public/guia/roxo-flor.webp) |
| Forest & Kim Starr · CC BY 3.0 | Forest & Kim Starr · CC BY 3.0 | João Medeiros · CC BY 2.0 |

### Data flow

```mermaid
flowchart LR
    A["Observation and photo"] --> B["Validation and moderation"]
    B --> C["Approved record"]
    C --> D["Public map and gallery"]
    C --> E["Tree history"]
    E -. "future research, not operational" .-> F["Sentinel-2 exploration"]
```

Remote sensing is a research direction separate from the published product. The diagram implies no scientific result or automatic detection.

## Features and scope

- Interactive map, spatial exploration and photographic observation submission.
- Gallery, tree history and moderation workflow.
- Spatial persistence in PostgreSQL/PostGIS, authentication and image storage through Supabase.
- Infrastructure prepared for geospatial analysis and future research.

**Not operational features:** AI species identification, flowering forecasts, satellite flowering detection and optimized routes. No scientific satellite-classification results are available in this project.

## Technologies

Next.js 16, React 19, TypeScript, Tailwind CSS, MapLibre GL, Supabase (PostgreSQL, PostGIS, Auth and Storage), Vitest and Playwright. The application uses Node.js server routes and Vercel deployment.

## Installation

**Requirements:** Node.js 22.12+ and npm. Development environment and external services must be configured.

```bash
git clone https://github.com/gustavobernardo1/mapa-dos-ipes.git
cd mapa-dos-ipes
npm ci
cp .env.example .env.local
# Fill .env.local with appropriate development credentials.
npm run dev
```

Open `http://127.0.0.1:3000`. Supabase is the default data backend; select the local backend explicitly only for development and tests. **Never commit credentials or personal information.** Consult [Database](docs/BANCO.md), [Architecture](docs/ARQUITETURA.md) and [Security](docs/SEGURANCA.md) before preparing services.

## Quality and tests

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

Also available: `npm run test:e2e` (requires configured environment) and `npm run check` (lint, typecheck, tests and build). **This documentation update did not execute or attest that these commands pass.**

## Exploratory research: remote sensing

One research hypothesis is to investigate possible spectral and temporal signatures of urban ipê flowering in Sentinel-2 images. The notebook [sentinel2_exploracao.ipynb](research/sentinel2_exploracao.ipynb) prepares STAC catalogue queries, cloud masking and exploration of B04/B08 bands and NDVI.

This direction **has not yet produced results with real data**. Ten-meter pixels may combine trees, soil, shadows, buildings and neighboring crowns; NDVI does not establish flowering or identify species. Inference requires verified samples, controls, uncertainty analysis and independent validation. See [methodology](docs/PESQUISA.md) and [exploratory notes](research/README.md).

## Documentation

- [Product and scope](docs/PRODUTO.md)
- [Architecture](docs/ARQUITETURA.md)
- [Database](docs/BANCO.md)
- [Security and privacy](docs/SEGURANCA.md)
- [Citizen science and research](docs/PESQUISA.md)
- [Sentinel-2 exploration](research/README.md)

## Licensing and data

There is no general root `LICENSE` file. Publishing code does not automatically authorize reuse. Photographs and participant records also require specific assessment of rights, consent, privacy and provenance.
