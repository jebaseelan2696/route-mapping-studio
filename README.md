# Route Mapping Studio

Standalone route-map editor and printable route report generator. Built with HTML, CSS, JavaScript, Leaflet, OpenStreetMap and OSRM.

## Open locally

Serve this directory with any static web server, or publish with GitHub Pages from the root of the main branch. The demonstration passcode is defined in app.js. It is a browser-only convenience lock, not real authentication. Never use the website for confidential, operational or sensitive locations or personal data.

## Usage

Select landmarks in travel order; rename, drag or reorder them as needed. Automatic road alignment is selected by default; choose Calculate route and confirm the public routing request. Enable automatic recalculation only for non-sensitive example locations. Road routing uses the FOSSGIS public OSRM service; unknown roads or network failures may prevent a route. Manual mode is available for straight-line segments.

You can edit distances, reposition callouts, save and open JSON project snapshots locally, print to PDF, export a PNG of the current view, and download an Excel-compatible .xlsx workbook. Exported map tiles depend on browser availability and CORS. Check all measurements and labels before using a report.

The map uses OpenStreetMap attribution, public tile server policy (https://operations.osmfoundation.org/policies/tiles/) and lightweight OSRM routing (https://routing.openstreetmap.de/about.html). No service uptime or accuracy is guaranteed. Only use illustrative demonstration data.
