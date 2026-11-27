# bebrix-oauth
OpenRouter OAuth Callback

## What this is

This repository hosts the callback page for signing in to OpenRouter. When an app connects to OpenRouter through the login flow (OAuth with PKCE), OpenRouter sends the browser back to this page with an authorization code. The page passes the code back to the app, and the app exchanges it for an API key.

That is what makes connecting OpenRouter easy: one simple login, with no API key to create and paste by hand.

## Keep this repository public

This page has to stay reachable at its public web address, which is served from this repository, and the OpenRouter login flow points at that address. If the repository is made private, the page stops loading and the login breaks.

It may look like a small utility repo, but it is part of a working connection. Please leave it public.
