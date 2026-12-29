# retention-pond-page

the "add" page for oz's music library: a static web page with one
omni-box where you type to search YouTube and SoundCloud, or paste a
link (YouTube, SoundCloud, or Suno) to queue it for download into the
library. it shows the download queue, per-download status, disk space,
and download history, and finished tracks can be played from the page.

preview (staging copy): https://retention-pond-page.preview.casuconsulto.click
(the page is served only on that staging host; the service API it talks to lives at
https://add.casuconsulto.click)

## what it does

- **search**: plain text searches YouTube and SoundCloud side by side,
  with load-more per section and multi-select queueing. Suno is
  link-only — its search is auth-gated, so text search never asks Suno.
- **paste a link**: a YouTube/SoundCloud/Suno URL (or a bare Suno clip
  id) is queued as a download; the service works out the source from
  the host. playlists/albums/sets queue as a batch (at most 200 at a
  time), reporting how many were already in the library.
- **queue watching**: live queue with cancel for pending rows and
  delete for finished ones; completed rows move to a download-history
  list after about an hour.
- **status line**: one line per download worker showing whether each
  source is healthy, so a walled source is visible instead of silent.

## how it works

this repo is only the front end: `index.html` + `add.css` + `add.js`,
no build step. the page talks to a separate download service (the
"retention pond" / tunes-add service, not in this repo) whose base URL
is the `data-service` attribute on the page's main section
(`https://add.casuconsulto.click`). all searching, downloading,
tagging, and library storage happen service-side; the page polls the
service for queue and disk status.

## structure

```
index.html   page shell; data-service points at the download service
add.js       search, queue, history, status polling
add.css      styles
tests/       site smoke test
```

## run / test

serve statically and open it — note it will talk to the live service
named in `index.html`, so queueing from a local copy queues real
downloads:

```
python3 -m http.server 8000
# then open http://localhost:8000
```

tests, with node:

```
node --test tests/site-smoke.test.mjs
```

## status / notes

personal infrastructure for growing one person's music library.
deploys go through the org's deployment driver (the tool that deploys
projects from a registry manifest and verifies a per-deploy token live
on the site).

- [docs/history.md](docs/history.md) — history moved out of this readme

## glossary

| term | meaning |
|---|---|
| oz | the maintainer |
