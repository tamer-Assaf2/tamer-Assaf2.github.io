# Tamer Ali Assaf - Geospatial Engineering Portfolio

Static personal portfolio designed for GitHub Pages. The site presents GIS engineering, spatial automation, operational platforms, full-stack development, public web projects, and GeoAI research.

## Version 2 foundation

The portfolio separates client systems, institutional GIS, applied research, engineering tools, and public web work. Company-related projects are presented through concise professional overviews. Internal implementation and organizational information remain confidential.

Current case studies:

- `projects/index.html`: crawlable project collection and internal-linking hub
- `projects/aman-geo-portal.html`: confidentiality-first overview of Aman Geo Portal, an enterprise geospatial data platform
- `projects/ramallah-digital.html`: financial management and media platform, with invoicing, accounting, payments, and reporting
- `projects/rawabi-bus-tracking.html`
- `projects/asfour-market.html`
- `projects/gemeco-academy.html`
- `projects/falcon-gis.html`
- `projects/dalal7.html`: bilingual personal and executive development platform with guided journeys, reports, payments, and corporate seats
- `projects/superplus.html`: bilingual water purification company website and product catalog with content administration
- `projects/perfectmood.html`: restaurant website and digital menu with categories, sizes, extras, availability, and content administration

- `projects/operational-analytics.html`: Power BI data preparation, DAX modeling, temporal and geographic reporting, and decision support; institutional records are excluded

Current technical insights:

- `insights/index.html`: crawlable technical-writing hub
- `insights/designing-real-time-vehicle-tracking-systems-with-gis.html`: published real-time vehicle-tracking architecture article (2026-10-17)
- `insights/arcgis-attribute-rules-arcade.html`: practical ArcGIS Attribute Rules article
- `insights/postgis-web-gis-spatial-applications.html`: PostGIS and Web GIS database design article
- `insights/road-routing-dijkstra-ckdtree.html`: Dijkstra and cKDTree road-routing article

Current commercial services:

- `services/index.html`: Enterprise GIS, PostGIS, WebGIS, and full-stack service offers

## Project structure

- `index.html`: semantic page content and SEO metadata
- `assets/style.css`: responsive light and dark themes
- `assets/analytics.css`: analytics showcase and case-study workflow using shared theme tokens
- `assets/insights.css`: editorial layouts for the Insights hub and articles
- `assets/script.js`: navigation, theme preference, and reveal behavior
- `assets/images/profile.jpeg`: profile portrait
- `assets/images/spatial-network.png`: generated geospatial project artwork
- `assets/images/tamer-assaf-geospatial-systems.jpg`: compressed, descriptive web and social image
- `open_graph/Geospatial_Engineer_Portfolio_Banner.png`: primary website sharing image
- `thumbanel_projects/`: project artwork and optimized WebP delivery copies
- `assets/docs/Tamer_Assaf_CV.pdf`: downloadable curriculum vitae
- `favicon.svg` and `site.webmanifest`: browser and installable-site identity
- `404.html`: custom not-found page with recovery navigation
- `projects/`: concise professional project overviews
- `services/`: outcome-led GIS and software engineering services
- `robots.txt` and `sitemap.xml`: search-engine discovery

No build step or runtime dependencies are required.

## Insights editorial workflow

- Markdown is the editorial source; reviewed static HTML is the public format.
- Unpublished Markdown drafts stay outside the tracked GitHub Pages output.
- The local `insight_files_md/` working directory is excluded through
  `.git/info/exclude`, which changes no repository or deployment behavior.
- Do not add `.nojekyll`, Jekyll configuration, or a build pipeline without
  separately verifying the configured Pages publishing source.
- Publication requires owner approval, an actual publication date, removal of
  draft-only `noindex` metadata, and final link and metadata validation.

## Publish

Push the contents of this directory to the root of `tamer-Assaf2/tamer-Assaf2.github.io`. GitHub Pages will serve `index.html` from the `main` branch.

## Privacy

The public case studies intentionally omit private source code, credentials, client contact data, databases, API keys, sensitive procedures, and confidential screenshots.

Aman Geo Portal is presented through its general purpose and professional contributions. Its proprietary implementation and organizational information remain confidential.

## Analytics presentation

The analytics case describes verified report definitions: four report views, 32 added DAX measures, Power Query preparation, a calendar dimension, and optional Python development utilities. No operational datasets, PBIX files, screenshots, private paths, or source code are copied into this website. Anaconda and Jupyter Notebook appear in the personal toolkit; the Power BI case does not claim notebook-based modeling or machine-learning results.
