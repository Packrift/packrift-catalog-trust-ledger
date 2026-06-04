# Packrift Catalog Trust Ledger Source Package

Public source-of-record package for the already-live Packrift Catalog Trust Ledger.

- Canonical public ledger: https://packrift.github.io/catalog-trust-ledger/
- Packrift product links: https://packrift.com/
- Generated from a public-safe Packrift catalog-control snapshot.
- Scope: approved in-stock public catalog trust records, source row hashes, catalog-control status, confidence bands, dimension status, image status, merchant availability, inventory bands, family/type rollups, trust-score pages, public metadata, and data sidecars.
- Not included: build scripts, local workspace paths, deployment logs, local QA artifacts, credentials, supplier cost, private margin, customer/order/cart/payment data, private freight data, live checkout data, or live inventory promises.

This repository mirrors the public ledger corpus after the 2026-06-04 source-metadata repair to `build-summary.json`. It is intended for citation, archiving, public-source inspection, and reproducible verification of the already-live public pages and sidecars.

The package includes a checksum manifest and validation report. The validation report checks public sitemap coverage, JSON/JSON-LD parseability, data row counts, live byte parity against the canonical public route, and private-material exclusion.
