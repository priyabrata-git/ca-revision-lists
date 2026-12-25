# Architecture

- Source notes are compiled into structured lists, then a Python build
  renders one self-contained HTML page (no framework, instant load) and a
  merged PDF for printing.
- Deployed as a static page on Vercel; updating a month means re-running
  the build and redeploying the single file.
