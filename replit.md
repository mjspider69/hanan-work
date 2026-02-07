# Gumming4U Website

## Overview
A static portfolio/agency website for Gumming4U, a creative agency. The site showcases clients, portfolio work, and services with animated backgrounds and interactive UI elements.

## Project Architecture
- **Type**: Static HTML website (single page)
- **Entry Point**: `index.html`
- **Server**: `server.py` — Python SimpleHTTPServer on port 5000
- **Styling**: Inline CSS in `index.html`
- **JavaScript**: Inline JS for canvas animation and scroll effects

## Directory Structure
- `/` — Root with `index.html` and `server.py`
- `/assests/` — Logo image
- `/clients/` — Client logo images
- `/portfolio/` — Portfolio project images

## Running
The site is served via `python3 server.py` on port 5000.

## Deployment
Configured as a static site with `.` as the public directory.
