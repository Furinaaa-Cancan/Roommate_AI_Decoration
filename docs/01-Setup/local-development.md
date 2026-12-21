# Local development

Use Python 3.11, Node.js 20 with npm, and Git. Run the commands in a macOS or Linux shell. Create the configuration files once and keep existing local settings when updating.

## 1. Prepare the project

```bash
git clone https://github.com/Furinaaa-Cancan/Roommate_AI_Decoration.git
cd Roommate_AI_Decoration
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
cp -n .env.example .env
cp -n frontend/.env.example frontend/.env.local
```

Use [backend/requirements.txt](../../backend/requirements.txt) for the running API. The root [requirements.txt](../../requirements.txt) contains a separate pinned dependency set for earlier experiments and dataset tools.

## 2. Configure the services

| File | Settings |
| --- | --- |
| `.env` | Set `GRSAI_API_KEY` for backend generation and a private `JWT_SECRET` for authentication. |
| `frontend/.env.local` | Set `BACKEND_URL` and `NEXT_PUBLIC_API_URL` to `http://localhost:8000`. Set `NEXTAUTH_URL` to `http://localhost:3000` and provide a private `NEXTAUTH_SECRET`. |
| `frontend/.env.local` | The Next.js generation route also reads `GRSAI_API_KEY` directly. Set it here for browser-based generation. Google sign-in uses `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. |

Use separate random values for the two secrets. Never put credentials in a variable with the `NEXT_PUBLIC_` prefix. Image requests may send room photos to the configured provider.

The database service defaults to SQLite at `backend/data/app.db`. It creates the data directory on initialization. To use MySQL, set `DB_TYPE=mysql` and configure the database variables in the root environment file. See the [SQL schema](../../database/schema.sql).

## 3. Start the API

From the repository root with the Python environment active, run the following commands.

```bash
cd backend
python -m uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

Open the [health check](http://127.0.0.1:8000/) or [interactive API reference](http://127.0.0.1:8000/docs). Use the backend directory as the working directory so Python can resolve the service imports.

## 4. Start the web app

In a second terminal at the repository root, run the following commands.

```bash
cd frontend
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). To check the setup without making a paid request, open [the style list](http://127.0.0.1:8000/api/v1/styles) and confirm that the API returns JSON.

## 5. Optional checkout images

For local checkout testing, create `frontend/public/payment/` and supply your own `wechat.jpg` and `alipay.jpg`. These images are publicly served by Next.js. Only use payment details you intend to display. See [local files and privacy](../03-Privacy/local-files.md).
