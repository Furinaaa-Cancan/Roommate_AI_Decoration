# Roommate AI web app

The Next.js frontend lets users upload a room photo, choose a design style, and edit selected regions of a generated image. The interface uses React, TypeScript, and Tailwind CSS.

## Development

Follow the [local setup guide](../docs/01-Setup/local-development.md) to configure the backend and `.env.local`. From this directory, run the following commands.

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The development server forwards requests for `/static/` to the API on port 8000.

| Command | Purpose |
| --- | --- |
| `npm run type-check` | Check TypeScript without emitting JavaScript |
| `npm run lint` | Run the configured Next.js linter |
| `npm run build` | Create a production build |
| `npm start` | Serve a completed production build |

## Directory guide

- [app](app/) contains the App Router pages and [API handlers](app/api/). The marketing group owns the public gallery at `/gallery`.
- [components](components/) contains shared controls, layout elements, and the [sample gallery](components/examples/SampleGallery.tsx) with mock data.
- [lib](lib/) holds the API client, authentication, design presets, and client state.
- [types](types/) contains TypeScript definitions.

The checkout page expects two operator-supplied QR images. See [local files and privacy](../docs/03-Privacy/local-files.md) before adding them.
