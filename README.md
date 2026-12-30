# BIOGEO | GIS & Cartography Portfolio

**Spatial research for Senegal and the Sahel** · Dmitry Petrov

[Explore the live portfolio →](https://biogeosite-next.vercel.app/)

BIOGEO is an independent biogeography, GIS and cartography project. The portfolio presents pilot spatial analyses, maps, methodologies and downloadable cartographic outputs using open geodata. It focuses on understanding territories, infrastructure, natural resources and environmental change in West Africa.

## GIS case studies

| Research theme | Project |
| --- | --- |
| Healthcare accessibility | [Dakar & Thiès (E2SFCA)](https://biogeosite-next.vercel.app/healthcare-access) |
| Urban sand and bare-surface pressure | [Sand pressure](https://biogeosite-next.vercel.app/sand-pressure) |
| Spatial concentration of conflict events | [Hotspots](https://biogeosite-next.vercel.app/hotspots) |
| Agroecological potential | [Land suitability](https://biogeosite-next.vercel.app/suitability-index) |
| Water infrastructure and accessibility | [Water access](https://biogeosite-next.vercel.app/water-access) |

### Related repositories

- [Dakar Healthcare Access E2SFCA](https://github.com/vt1hoy/dakar-healthcare-access-e2sfca) — analysis scripts, methodology and results.
- [Senegal GIS Data](https://github.com/vt1hoy/senegal_gis_data) — geospatial data catalogue.

## Technology and structure

The website is built with Astro and supports Russian, English and French. The case maps and PDFs are organized in public assets. The analytical methods and published maps are separate from the website implementation.

- `src/` — site pages and components
- `public/` — static map, image and PDF assets
- `scripts/` — asset optimization tools

## Local development

```bash
npm ci
npm run dev
npm run build
npm run preview
```

The project uses Astro 6 and Sharp. Use a Node.js version compatible with the project's installed Astro version. The optional asset-optimization task is `npm run optimize:assets`.

## En français

BIOGEO est un portfolio indépendant de cartographie et de systèmes d’information géographique (SIG), consacré au Sénégal et au Sahel. Il présente des études pilotes sur l’accessibilité aux services, les ressources et les transformations environnementales à partir de données géospatiales ouvertes. Les cartes sont des outils d’analyse et de discussion, non des évaluations officielles.

[Découvrir les études](https://biogeosite-next.vercel.app/) · [Profil GitHub de l’auteur](https://github.com/vt1hoy)
