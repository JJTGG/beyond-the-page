# Beyond the Page

**A digital scrapbook of a six-week Youth Power in Action journey.**

Beyond the Page documents a participant’s experience in the World Literacy Foundation’s Youth Power in Action (YAP) programme through learning, teaching, literacy action, advocacy, reflections and what comes next.

[Live project](https://beyond-the-page-two.vercel.app) · [Source](https://github.com/JJTGG/beyond-the-page)

![Beyond the Page public interface](docs/portfolio/beyond-the-page-public-2026-12-29.jpg)

*Actual public deployment, captured 29 December 2026. The screenshot is not a mockup.*

## Experience

- Chapter-based narrative with a contents menu and previous/next navigation.
- Six-week story, literacy actions, impact, reflections and gallery.
- Light and dark themes.
- Reaction counts served through a Next.js API route backed by Upstash Redis.

## Architecture

```mermaid
flowchart LR
 A[Page shell] --> B[Story chapters]
 C[Story and gallery data] --> B
 B --> D[Reaction section]
 D --> E[Next.js API]
 E --> F[Upstash Redis]
```

| Path | Purpose |
| --- | --- |
| `app/chapters/` | Narrative chapters |
| `app/components/` | Navigation, layout, reactions and theme |
| `app/data/` | Static story and gallery content |
| `app/api/react/route.ts` | Read and increment reaction counts |

Next.js 16, React 19, TypeScript, Lucide React, Upstash Redis and Vercel.

## Run locally

Use Node.js and npm. Configure your own Upstash Redis credentials through environment variables (`UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`) before using the reaction service. Do not commit credentials or use production Redis for local experiments.

```sh
npm install
npm run dev
npm run build
```

## Verification and scope

The public story home was loaded and visually reviewed on 29 December 2026. The repository had no GitHub Actions runs at the time of review. Reaction writes were not exercised, and a successful build was not independently verified during this audit. No gallery photographs or personal details were copied into this README screenshot.

## License

No license file is currently present; reuse terms are not defined.
