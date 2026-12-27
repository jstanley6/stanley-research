# Stanley Research Group — Website

A deployed Node.js and Express informational website presenting research and public-records services. This repository contains a public-facing site, not a research database or case-management system.

## Live website

**[Visit Stanley Research Group](https://stanleyresearchgroup.com/)** (Railway-hosted)

The production homepage returned HTTP 200 and the Railway deployment reported SUCCESS on December 27, 2026.

## Technical structure

- `index.html`: public-facing site content and layout.
- `server.js`: Express static-file hosting and page fallback.
- `package.json`, `package-lock.json`: Node dependencies and startup commands.

## Local development (optional developer setup)

The package declares Node.js 18 or newer. Use a supported Node.js environment.

```sh
npm ci
npm start
```

By default, the server listens on port 3000; the `PORT` environment variable can override it.

## Scope and status

This README describes the software structure only. No case files, credentials, private records or client data should be added to this public repository. Review public-content and data-handling requirements separately before deploying changes.

The live homepage and local server route were verified on December 27, 2026. The production dependency audit reported zero vulnerabilities after compatible lockfile updates. Mobile layout and accessibility remain separate checks.
