# Stanley Research Group — Website

A small Node.js and Express website presenting research and public-records services. The repository contains a static informational/marketing page, rather than a research database or case-management system.

## Technical structure

- `index.html`: public-facing site content and layout.
- `server.js`: Express static-file hosting and page fallback.
- `package.json`, `package-lock.json`: Node dependencies and startup commands.

## Local development

The package declares Node.js 18 or newer. Use a supported Node.js environment.

```sh
npm ci
npm start
```

By default, the server listens on port 3000; the `PORT` environment variable can override it.

## Scope and status

This README describes the software structure only. No case files, credentials, private records or client data should be added to this public repository. Review public-content and data-handling requirements separately before deploying changes.

The source and existing website content are unchanged by this documentation update. The local server and production deployment have not been re-tested as part of this pass.
