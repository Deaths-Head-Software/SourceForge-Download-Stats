

SourceForge Download Stats — a two-file tool that queries the SourceForge Download Stats API and visualizes the results.

sf-stats-server.py — a lightweight Python server (port 8899) that serves the HTML page and proxies requests to SourceForge using curl. This sidesteps both CORS restrictions and SourceForge's bot detection, which blocks Python's HTTP libraries. No dependencies beyond Python and curl.
Features

    Username lookup — enter a SourceForge username, click "Find Projects," and it scrapes their profile page to populate the project list
    Manual project entry — comma-separated project slugs, with removable chips
    Date range and period controls — pick any start/end date (defaults to all time), with auto/daily/weekly/monthly granularity
    Overview tab (multi-project) — grand total, comparative bar chart, combined timeline with all projects overlaid, and a ranked totals table
    Per-project views — total downloads, average per period, peak day, top OS; a downloads-over-time line chart; OS breakdown doughnut; top-10 countries horizontal bar; plus sortable data tables for downloads, OS, and countries
    Dropdown navigator with prev/next arrows to step through all projects
    CSV and JSON export per project

