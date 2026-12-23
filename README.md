# Helix Labs — Open-Source AI & Systems

Official open-source AI & systems hub and auto-syncing projects portal for **Helix Labs** ([GitHub](https://github.com/harnamkhalsa)).

**Live Portal:** https://harnamkhalsa.github.io/

## Features

- **Zero-Edit Auto-Syncing Catalog:** Fetches public repositories from the GitHub REST API (`users/harnamkhalsa/repos?sort=updated&per_page=50`) on load with a 5-minute `sessionStorage` cache and a manual **Refresh Live from GitHub** button.
- **SSR-First Performance & SEO:** Pre-renders the flagship **HelixMCP** project card, structured `@graph` JSON-LD (`CollectionPage`, `ProfilePage`, `ItemList`, `SoftwareApplication`), OpenGraph/Twitter tags, `sitemap.xml`, `robots.txt`, and `llms.txt` directly in static files.
- **Instant Filtering & Discovery:** Client-side search across name, description, topics, and language, auto-generated language filter pills, sorting (`Recently Updated`, `Most Stars`, `Name A–Z`), and an optional fork toggle.
- **Dark-First with Crisp Light Mode:** Zero-FOUC theme toggle stored in `localStorage`, high-contrast accessible palette, responsive layout from `390px` mobile to `1440px+` desktop.
- **Hardened & Zero-Bloat:** Static HTML/CSS/JS with zero external tracker scripts, zero third-party frameworks, zero `innerHTML` rendering of API strings, and strict URL protocol validation.

## Featured Project

- **[HelixMCP](https://harnamkhalsa.github.io/HelixMCP/)** ([Source](https://github.com/harnamkhalsa/HelixMCP) · [Latest Release](https://github.com/harnamkhalsa/HelixMCP/releases/latest)) — Universal Pure-Go local MCP server (~11 MB RAM, 0 npm dependencies, 5 free tunnel modes, 14 MCP tools, OAuth 2.1 + PKCE).

## Structure

- `index.html` — Complete portal markup, styling, structured data, and live GitHub discovery script.
- `og-card.png` — `1200×630` social preview card.
- `favicon.svg` — Vector favicon matching the portal brand mark.
- `robots.txt` — Search and AI crawler allow rules with sitemap directive.
- `sitemap.xml` — Canonical sitemap indexing the hub, `llms.txt`, and `HelixMCP/`.
- `llms.txt` — GEO/AIO markdown index for language models and AI search engines.
- `.nojekyll` — Disables Jekyll preprocessing on GitHub Pages.
