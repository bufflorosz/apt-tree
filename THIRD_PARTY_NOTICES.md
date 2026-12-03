# Third-party JavaScript notices

This application loads the following pinned browser libraries from public CDNs. The application does not bundle copies of these libraries.

- **AG Grid Community 36.3.0** — MIT License. CDN: `https://cdn.jsdelivr.net/npm/ag-grid-community@36.3.0/dist/ag-grid-community.min.js`. License: https://github.com/ag-grid/ag-grid/blob/latest/LICENSE.txt
- **Apache ECharts 6.1.0** — Apache License 2.0. CDN: `https://cdn.jsdelivr.net/npm/echarts@6.1.0/dist/echarts.min.js`. License: https://www.apache.org/licenses/LICENSE-2.0

The browser loader uses jsDelivr first and unpkg as a fallback. Versions are pinned intentionally so a CDN's `latest` tag cannot silently change the runtime API.
