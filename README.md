# Capstone_Project
Fall 2026 - CS 4485 - Priya Narayanasami Team 6

Assessment Helper manages faculty teaching observations: who is due for an evaluation, who observes them, the observation form and signatures, and the reports the Assessment Committee needs.

| Folder | What's in it |
| --- | --- |
| `App/frontend` | React + TypeScript app (Vite, Tailwind) |
| `backend` | Express + TypeScript API |
| `database` | PostgreSQL schema and migrations |
| `Scripts` | Fake faculty data and the script that loads it |

## Setup

You need Git and Node.js 22.

If you only want to see the app or work on the UI, do the first section and stop there. It runs on mock data, so you don't need a database or any credentials.

### Run the frontend with mock data

```sh
git clone https://github.com/elbalser0/Capstone_Project.git
cd Capstone_Project/App/frontend
npm ci
cp .env.example .env
npm run dev
```

Open http://localhost:5173 and sign in with one of these. Any password works.

| Email | What you can see |
| --- | --- |
| `maya.lin@demo.edu` | Faculty |
| `elena.ruiz@demo.edu` | Faculty |
| `linda.chen@demo.edu` | Faculty and Committee |

Anything you change is reset when you reload the page.

### Run the whole thing

For this you also need access to the team's database and Firebase project. Ask a teammate for:

- the `DATABASE_URL` connection string
- a Firebase service account key (a JSON file)
- the Firebase web config (the `VITE_FIREBASE_*` values)
- a login for the app

Send these privately and don't commit them.

#### 1. Backend

From the root of the repo:

```sh
cd backend
npm ci
cp .env.example .env
```

Save the service account key as `backend/serviceAccountKey.json` (Git already ignores that name), then fill in these two lines in `backend/.env`:

```
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE
GOOGLE_APPLICATION_CREDENTIALS=./serviceAccountKey.json
```

Check that the database connects, then start the server:

```sh
npm run db:check
npm run dev
```

The API runs on port 3000. `curl http://localhost:3000/api/health` should return `{"status":"ok"}`.

#### 2. Frontend

In a second terminal:

```sh
cd App/frontend
npm ci
cp .env.example .env
```

Edit `App/frontend/.env` so it points at the real backend:

```
VITE_USE_MOCKS=false
VITE_AUTH_MODE=firebase
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

Fill in the Firebase values, run `npm run dev`, and open http://localhost:5173.

## Using your own database

Skip this if you're using the shared one, which is already set up.

You need PostgreSQL and Python 3. From the root of the repo:

```sh
createdb assessment
psql -d assessment -f database/schema.sql
pip install "psycopg[binary]"
python3 Scripts/load_seed_data.py --url "postgresql://USER:PASSWORD@localhost:5432/assessment"
```

Then put that same URL in `backend/.env`. The "does not exist, skipping" notices from `schema.sql` are normal, and you don't need to run anything in `database/migrations` on a new database.

If the loader says it can't reset the ID sequences, have the table owner run the SQL it prints. Otherwise the app will hit duplicate key errors when it adds rows.

### Logging in

The app matches your Firebase email to a row in the database, and the email has to be verified. The seeded professors have made-up `@example.edu` addresses, so they can't receive a verification email. You can create an already verified user from the `backend` folder (check with the team first, since this adds a user to the Firebase project):

```sh
node --env-file=.env --input-type=module -e "
import { initializeApp } from 'firebase-admin/app';
import { getAuth } from 'firebase-admin/auth';
initializeApp();
await getAuth().createUser({ email: 'EMAIL', password: 'PASSWORD', emailVerified: true });
"
```

Use an email from the `professor` table. If that professor is also in `ac_member`, you'll get the Committee view too.

Admin pages need a row in `app_admin`:

```sql
INSERT INTO app_admin (email, first_name, last_name)
VALUES ('you@example.edu', 'Your', 'Name');
```

## Tests

Run these inside `backend` or `App/frontend`:

```sh
npm run typecheck
npm test
```

The backend's database tests are skipped unless `TEST_DATABASE_URL` is set in `backend/.env`. Point it at an empty database whose name ends in `_test`. The tests wipe it, so never use the shared one.

## More docs

- [backend/README.md](backend/README.md): API endpoints and rules
- [App/frontend/README.md](App/frontend/README.md): pages and how they behave
- [database/README.md](database/README.md): schema and migrations
