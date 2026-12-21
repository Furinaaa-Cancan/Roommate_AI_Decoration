# Roommate AI

Upload a photo of an unfinished room, compare interior styles, and change individual surfaces or furniture without starting over.

[Get started](docs/01-Setup/local-development.md) · [View examples](docs/00-Overview/gallery.md) · [Privacy guide](docs/03-Privacy/local-files.md)

| Wabi-sabi | French vintage |
| --- | --- |
| ![Wabi-sabi interior](docs/00-Overview/images/wabi-sabi.jpg) | ![French vintage interior](docs/00-Overview/images/french-vintage.jpg) |

## Run locally

Follow the [setup guide](docs/01-Setup/local-development.md) to install dependencies and configure your API key. Then start both services from the repository root in separate terminals.

**FastAPI** · With the Python environment active

```bash
cd backend
python -m uvicorn main:app --reload
```

**Next.js**

```bash
cd frontend
npm run dev
```

Open [localhost:3000](http://localhost:3000). Image generation sends photos to an external provider and may incur charges.
