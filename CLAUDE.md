# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SCIMaP (Science & Community Impacts Mapping Project) is a React-based web application that visualizes the economic and employment impacts of federal funding cuts to scientific research. The site powers [scienceimpacts.org](https://scienceimpacts.org/) and provides interactive data-driven visualizations showing how proposed changes to federal funding affect science, the economy, and healthcare.

## Development Commands

### Core Development
- `npm run dev` - Start development server (runs on host 0.0.0.0:5173)
- `npm run build` - Build for production (includes TypeScript compilation)
- `npm run preview` - Preview production build locally

### Code Quality
- `npm run lint` - Run ESLint for code quality checks
- `npm test` - Run Vitest test suite

### Environment Setup
The Vite dev server is configured to accept connections from `robco.mammoth-atlas.ts.net` in addition to localhost.

## Architecture Overview

### Frontend Structure
- **Framework**: React 19 + TypeScript + Vite
- **Styling**: TailwindCSS 4.x + Mantine UI components + Emotion
- **Maps**: Deck.GL with MapLibre GL for geospatial visualization
- **State Management**: React hooks (no Redux/Zustand)
- **Analytics**: Google Analytics 4 + PostHog
- **Error Monitoring**: Sentry (enabled only in production)

### Key Directories
- `src/components/` - React components including maps, modals, and UI elements
- `src/layers/` - Deck.GL layer configurations for map rendering
- `src/data/` - Static data files and type definitions
- `src/utils/` - Utility functions for analytics and other shared logic
- `functions/` - Cloudflare Workers serverless functions
- `python/` - Data processing scripts and Jupyter notebooks
- `public/` - Static assets

### Core Application Flow
The app is tab-based with these main views:
1. **Map** (`LossMap.tsx`) - Interactive map showing funding cut impacts by state/district
2. **Budget** (`FS26Map.tsx`) - FY2026 budget proposal visualization
3. **Quiz** - Interactive assessment tool
4. **Learn More** - Educational content
5. **About** - Project information and methodology
6. **Action/Advocacy** - Ways to take action
7. **Report Cards** - State-specific impact reports

### Map Architecture
- Uses Deck.GL for high-performance WebGL rendering
- Two main map components: `LossMap` (main view) and `FS26Map` (budget view)
- Layer system with base layers (IDC, TERM, TOTAL, BLANK) and overlays (GRANTS, BLANK)
- Data served from `https://data.scienceimpacts.org/` as vector tiles
- Custom clustering for grant markers using `supercluster`

### Data Pipeline
- Python scripts in `python/` directory process raw data
- Jupyter notebooks for analysis and visualization generation
- Data is processed and served as vector tiles for map rendering
- Constants defined in `src/constants.ts` for API endpoints and formatting

### URL Routing & Experiments
- Single-page app with client-side routing based on path
- `/fy26` or `/fy2026` routes automatically switch to budget view
- `/report` shows state-specific report cards
- URL parameters support experimental conditions (`CONDITION`, `PROLIFIC_PID`)
- Analytics tracking for experimental features

### Analytics Integration
- Dual analytics setup: Google Analytics 4 + PostHog
- Custom event tracking in `src/utils/analytics.ts`
- PostHog hosted at `https://posthog.scienceimpacts.org`
- Experiment tracking with PROLIFIC_PID support

### Testing Setup
- **Framework**: Vitest + jsdom
- **React Testing**: @testing-library/react + jest-dom
- Tests located alongside components or in `__tests__` directories
- Run single test: `npm test -- filename`

## Development Guidelines

### Map Development
- Map layers are defined in `src/layers/` directory
- Use existing Deck.GL patterns for new visualizations
- Vector tile data endpoints are defined in `src/constants.ts`
- Consider performance implications when adding new layers

### Component Architecture
- Follow existing patterns in `src/components/`
- Use Mantine components for UI consistency
- Maintain responsive design principles
- Include analytics tracking for user interactions

### Data Integration
- Static data lives in `src/data/`
- External data served from `https://data.scienceimpacts.org/`
- Use type definitions for data structures
- Consider caching implications for large datasets

### Environment Configuration
- Sentry is conditionally enabled via `SENTRY_ENABLED=true`
- PostHog configuration in `src/constants.ts`
- Development server configured for local network access

### Python Data Pipeline
- Use conda environment defined in `python/conda_env.yml`
- Jupyter notebooks for exploratory analysis
- Production scripts for automated data updates
- Coordinate with frontend data expectations