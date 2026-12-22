# Homepage system

A PHP and JavaScript homepage system. It builds a menu and pages from JSON files, so the content can change without changing the code.

| Field  | Value |
|--------|-------|
| Type   | site |
| Client | internal |
| Status | archived |
| Stack  | PHP, vanilla JavaScript, SCSS |

## Setup

Serve `index.php` from a PHP web host. Put your page JSON files in `data/`. If `data/` has no JSON files, the example pages in `example/` load instead. Compile `styles.scss` to `styles.css` (the compile command isn't documented).

## Test

none

## Deploy / release

none

## Configuration

| Name | Purpose | Source |
|------|---------|--------|
| Page files | Content for each page, one JSON file per page | `data/` (falls back to `example/`) |
| Default page | Page shown first | `defaultPageId` in `script.js` (default `"home"`) |

## Links

- Repository: git@github.com:JWRDCLLC/homepage-system.git
- Live / staging site: none
- Tickets or docs: none
