![Roommate AI — French vintage interior with a wrought-iron staircase and green velvet seating](docs/00-Overview/images/roommate-cover.png)

<p align="center">
  <a href="docs/00-Overview/gallery.md">View gallery</a>
  &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="docs/01-Setup/local-development.md">Get started</a>
  &nbsp;&nbsp; / &nbsp;&nbsp;
  <a href="docs/03-Privacy/local-files.md">Privacy</a>
</p>

<p align="center">
  <strong>Roommate AI</strong> turns a room photo into a set of interior design concepts.<br>
  Compare finishes, change the furniture, or refine a single detail.
</p>

![The same stair hall before renovation, with natural wood and plaster, and with classic paneling](docs/00-Overview/images/roommate-studies.png)

<details>
<summary><strong>Run locally</strong> &nbsp;·&nbsp; Next.js &amp; FastAPI</summary>

Follow the [setup guide](docs/01-Setup/local-development.md) to install dependencies and configure your API key. Open two terminals at the repository root.

**API** · Activate the Python environment, then run

```bash
cd backend
python -m uvicorn main:app --reload
```

**Web app**

```bash
cd frontend
npm run dev
```

Open [localhost:3000](http://localhost:3000). Image generation sends photos to an external provider and may incur charges.

</details>
