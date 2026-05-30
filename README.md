# dom-lens-mf-remote

Webpack 5 Module Federation **remote** for the
[DOM Lens](https://github.com/ingscarrero/dom-lens) example. Exposes
`./Widget` and `./Counter` through `remoteEntry.js`. Consumed by
[`dom-lens-mf-host`](https://github.com/ingscarrero/dom-lens-mf-host).

This repo exists so DOM Lens's "GitHub source mappings" feature
(Modules tab → 🐙 View on GitHub) has a real-world target. In DOM
Lens Settings, add:

| Field | Value |
|---|---|
| Label | MF demo remote |
| URL pattern | `localhost:3002` |
| Repository | `ingscarrero/dom-lens-mf-remote` |
| Branch | `main` |

## Run it

```bash
pnpm install
pnpm start
```

Then open http://localhost:3002 (standalone preview) or run the
host at http://localhost:3001 too.

The full demo (host + remote together via `concurrently`) is in
the [DOM Lens repo](https://github.com/ingscarrero/dom-lens) under
`examples/mf-demo`.
