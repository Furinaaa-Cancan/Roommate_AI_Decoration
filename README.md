# Roommate AI

Preview a renovation from a photo of an unfinished room. Choose a room type and a design style, generate a furnished concept, then select a wall, floor, or piece of furniture to try a different finish.

[Quick start](docs/01-Setup/local-development.md) · [Web app](frontend/) · [API](backend/main.py) · [Local files and privacy](docs/03-Privacy/local-files.md)

![Roommate AI home page](docs/00-Overview/images/home.png)

## Explore the design workflow

| Upload a room photo | Select an area to edit |
| --- | --- |
| ![Photo upload screen](docs/00-Overview/images/upload.png) | ![Selective editing controls](docs/00-Overview/images/editor.jpg) |
| **Wabi-sabi** | **French vintage** |
| ![Wabi-sabi interior](docs/00-Overview/images/wabi-sabi.jpg) | ![French vintage interior](docs/00-Overview/images/french-vintage.jpg) |

<details>
<summary>More examples</summary>

![Style comparison](docs/00-Overview/images/style-comparison.jpg)
![Modern luxury interior](docs/00-Overview/images/modern-luxury.jpg)
![Cream interior](docs/00-Overview/images/cream.jpg)

</details>

## Run locally

The [setup guide](docs/01-Setup/local-development.md) covers the two development servers, API keys, and optional checkout assets. The web interface uses Next.js and TypeScript. FastAPI handles uploads, segmentation, inpainting, and saved designs. Image generation uses an external provider and may incur charges.

Use photos you have permission to share. The local server exposes uploaded images and masks through `/static`. Keep it on a trusted network.

## Repository guide

| Directory | Contents |
| --- | --- |
| [frontend](frontend/) | Browser UI, sign-in, checkout, and Next.js API routes |
| [backend](backend/) | FastAPI routes, design prompts, model integrations, and tests |
| [database](database/) | SQL schema for MySQL |
| [scripts](scripts/) | Dataset download utility |
| [docs](docs/) | [Screenshots](docs/00-Overview/images/), [setup](docs/01-Setup/local-development.md), [API and dataset notes](docs/02-API-and-Data/api-and-datasets.md), [privacy](docs/03-Privacy/local-files.md), and [product planning](docs/04-Planning/product-plan.zh-CN.md) |

The original product plan and dataset notes are in Chinese. Pricing, performance targets, and roadmap items in the plan are proposals.

Copyright 2024 Roommate AI. All rights reserved.
