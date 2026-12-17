# CEE Quiz Game

A browser-based CEE practice quiz built from standalone HTML pages and JavaScript. The repository contains several page variants: cee.html, ceee.html, quiz.html, quizz.html, and quiz,html.

## Run locally
No package installation is defined in this repository. Open cee.html directly in a modern browser, or start a local HTTP server from the repository root:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000/cee.html.

## Repository contents
- cee.html — primary CEE quiz page candidate.
- ceee.html, quiz.html, quizz.html, quiz,html — additional variants retained in the repository.
- node.js — standalone Node.js script; it is not declared as the app server in a package manifest.

## Current limitations
There is no package manifest, automated test command, or documented backend service. These are separate page variants; do not assume they share state or that one is the canonical production build until compared.

## Application preview

![CEE Entrance Quiz main interface](docs/images/home-preview.png)
