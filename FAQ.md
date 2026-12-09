# Frequently Asked Questions

For full instructions, see the linked project documentation. It is maintained with the application and is the source of truth.

## Does the app include D&D PDFs or cover art?

No. The built-in catalog contains bibliographic metadata, not PDFs or cover art. Link PDFs you already have permission to use. See [Import an existing PDF library](https://github.com/hematic/dnd-collection-tracker/blob/main/docs/guide/pdf-import.md).

## Is this a hosted service?

The app is designed to be self-hosted. There is also a [read-only live demo](https://dnd-demo.hematic.net/) for exploring the catalog. For your own instance, see [Docker hosting](https://github.com/hematic/dnd-collection-tracker/blob/main/docs/hosting/docker.md).

## Does importing PDFs move or modify my files?

No. Scanning is read-only: it suggests catalog matches based on file and folder metadata, and does not move, copy, rename, or modify PDFs. Nothing is linked until you approve it. See [Import an existing PDF library](https://github.com/hematic/dnd-collection-tracker/blob/main/docs/guide/pdf-import.md).

## Does the app have its own login?

It supports optional **built-in OpenID Connect (OIDC)** login (compatible with Pocket ID, Authentik, Authelia OIDC, and Keycloak) as well as reverse-proxy forward auth. The local-only Docker setup has no login and should stay local. For shared or remote deployments, you can require OIDC login for everyone, or allow public read-only browsing on a single hostname with a **Sign in** button for admins and elevated readers. Admins can also create **Access Groups** in the app to limit readers (or anonymous guests) to specific editions, book types, settings, series, tags, or individual books. See [Reverse proxy and login](https://github.com/hematic/dnd-collection-tracker/blob/main/docs/hosting/reverse-proxy.md).

## Is a CSV export a backup?

No. CSV exports are for inventory data, not for restoring an installation. Use a full data-directory backup for disaster recovery, or the in-app JSON backup for portable collection data; each includes different information. See [Back up and restore](https://github.com/hematic/dnd-collection-tracker/blob/main/docs/hosting/backup.md).

## Where do I find troubleshooting steps?

- For Docker and OCR worker problems, see [Docker hosting](https://github.com/hematic/dnd-collection-tracker/blob/main/docs/hosting/docker.md#troubleshooting).
- For authentication, proxy, or access errors, see [Reverse proxy troubleshooting](https://github.com/hematic/dnd-collection-tracker/blob/main/docs/hosting/reverse-proxy.md#troubleshooting).
- For PDF indexing behavior, see [Search inside your PDFs](https://github.com/hematic/dnd-collection-tracker/blob/main/docs/guide/pdf-search.md).
