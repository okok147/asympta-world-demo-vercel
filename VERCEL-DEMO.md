# Asympta World · September 2026 Demo

This is an independently deployable preservation of the Asympta World application demonstrated in **[Asympta World Demo](https://www.youtube.com/watch?v=uzYoORvLZhA)** (published 2026-09-01).

- **Source snapshot:** [okok147/asympta-world @ ae4a53b](https://github.com/okok147/asympta-world/tree/ae4a53b222947a8b9e9d95efd9638553579a192d), the last commit before the video was published.
- **Purpose:** Preserve the interactive city map, intent composer, agent coordination and approval-oriented simulation shown in the video.
- **Runtime:** Next.js 16 (native `next build`) on Vercel. The original application used vinext/Cloudflare; this copy intentionally changes only build/deployment scripts and records its source revision.
- **Relation to current Asympta World:** This demo is an independent website. The current primary application remains at [GitHub Pages](https://okok147.github.io/asympta-world/).

## Development

```sh
npm ci
npm run typecheck
npm run build
npm run dev
```

## Integrity and scope

This is a video-era snapshot rather than a modernized multi-tenant production service. Agents, marketplace orders and approvals in the demo are **simulations** unless explicitly connected to verified services. Do not use it as evidence of actual purchases, real users, fulfilment or transfers.

The map uses OpenStreetMap/OpenFreeMap resources via third-party tile delivery and requires an internet connection. Public third-party agent APIs from the original repo are **not** auto-configured in this standalone deployment. Keep secrets and user data out of version control.
