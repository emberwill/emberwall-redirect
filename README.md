# Emberwall redirect site

This static site forwards pages from `emberwall.net` to the same paths on `https://relativelygoodregulation.org`. Its file inventory comes from Emberwall's `_site` at commit `a8d3ffe`. The PDFs, ZIPs, text files, JSON files, and XML files are copies of the original files.

The catch-all works when the static host serves `404.html` for missing paths and keeps the requested URL in the browser. JavaScript keeps the path, query string, and fragment. The meta refresh and visible link use the page's listed destination, or `/404.html` for a missing path.
