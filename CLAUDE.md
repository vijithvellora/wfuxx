# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A single-file PHP web frontend (`wfuxx.php`) that lets you run `ffuf` and `gobuster` (web fuzzing / directory enumeration tools) from a browser. There is no build system, no package manager, and no test suite — the entire application is one self-contained PHP file.

## Deployment

Copy `wfuxx.php` to your web server's document root:

```bash
wget https://raw.githubusercontent.com/profmoriarity/wfuxx/master/wfuxx.php -O /var/www/html/wfuxx.php
```

Required server-side dependencies (must be installed and on `$PATH`):

```bash
go get github.com/ffuf/ffuf
go get github.com/OJ/gobuster
```

Wordlists must be cloned to `/lists/` on the server:

```bash
git clone https://github.com/profmoriarity/lists.git /
```

## Architecture

`wfuxx.php` is a single HTML+PHP file with no separation of concerns by design:

- **HTML/Bootstrap form** (lines 1–90): Renders a Bootstrap 4 form with fields for target URL, tool selection (`ffuf` / `gobuster`), wordlist selection, threads, extensions, filters, and a hardcoded password field.
- **PHP execution block** (lines 94–167): On POST, validates the password (`zing == 'weakpass'`), then constructs and runs a shell command via `popen()`, streaming output back to the browser in real time using output buffering (`ob_end_flush` + `fread` loop).

The password check uses `extract($_REQUEST)` to populate variables from form fields, then checks `$zing`. The wordlist paths are hardcoded as `<option>` values pointing to `/lists/*.txt`.

### ffuf command shape
```
ffuf -s -w <list> -u <target>/FUZZ -t <threads> [-fc <exclude>] [-mc <filter>] [-e <ext>]
```

### gobuster command shape
```
gobuster dir -u <target> -w <list> -t <threads> -z [--wildcard] [-b <exclude>] [-s <filter>] [-x <ext>]
```

## Key Conventions

- The default password is `weakpass` (the `zing` field). Change this before deploying publicly.
- Filters default to `200,301,302`; exclusions default to `400,404,403,500`.
- Thread count defaults to `100`.
- The `wildcard` option only applies to gobuster.
- CDN assets (jQuery, Popper, Bootstrap JS, Bootswatch CSS) are loaded from external CDNs — the app requires internet access or locally mirrored versions to render correctly.

## Open TODOs (from README)

1. Take wordlists dynamically from a directory (instead of hardcoded `<option>` list).
2. Enable saving output for future use.
