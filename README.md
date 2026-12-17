# Auction Website

An auction website built for CS 370 during Fall 2025 by Rishav, Will, and Caleb.

## Overview

The application supports user registration and login, auction listings, selling items, bidding, and transaction-related workflows. The site uses Python CGI handlers, HTML/CSS, and a MySQL database.

## Project layout

- `public_html/` — web-facing files and CGI handlers
- `public_html/cgi/` — Python request handlers and shared utilities
- `auction-auth/` — database configuration, schema, and authentication-related files
- `auction-auth/sql/` — database schema and SQL documentation

## Recorded deployment URL

The project testing notes identify the following URL as the site root:

<https://blue.cs.sonoma.edu/~cafcode/>

This URL is recorded for project reference; current availability may depend on the course server and deployment status.

## Local development

Local setup instructions still need to be documented. At a minimum, setup requires:

1. Python with the dependencies listed in `auction-auth/requirements.txt`.
2. A MySQL database initialized from `auction-auth/sql/schema.sql`.
3. Local database configuration in the appropriate configuration file.
4. A CGI-capable web server configured to serve `public_html/`.

Do not commit passwords, API keys, or other deployment credentials.

## Testing

Feature-specific testing notes are kept in `public_html/cgi/`. The main application workflows should be tested with both logged-out and authenticated users.

## Status

This README is a project overview and setup outline. Detailed deployment, database configuration, and test instructions can be expanded as the project is maintained.
