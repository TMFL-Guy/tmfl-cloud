# TMFL Cloud

TMFL Cloud is the public data hub for the TeenyMates Football League (TMFL).

It is intended to provide a shared, version-controlled source for public league information used by the TMFL Fan Portal and Commissioner Portal.

## Public data

- `data/teams.json` — team information
- `data/schedule.json` — league schedule and game results
- `data/standings.json` — standings
- `data/news.json` — league news and announcements
- `data/settings.json` — public league-wide settings

## Important security boundary

This repository is public. Anyone can view its contents, so it must contain only information intended to be public.

**Never store passwords, password hashes, authentication tokens, private fan information, or other secrets here.** A public GitHub repository and a static GitHub Pages site cannot, by themselves, provide secure private user accounts or a trusted write API for visitors.

The Commissioner Portal can publish approved public league data here. The Fan Portal can read that public data.

## Data format

The JSON files start with empty collections and can be expanded as the league's data model is finalized. Keep the files valid JSON so they can be read by browser-based apps.

## Changes

Use clear commit messages and keep each update focused on the data or documentation being changed.
