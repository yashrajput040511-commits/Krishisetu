# KrishiSetu – Run Locally on Windows

KrishiSetu is an agricultural equipment rental app with three roles: Farmer, Equipment Owner and Admin. It has an equipment marketplace, bookings that check for date clashes, a calendar date picker, a farmer-to-farmer handover approved by the owner, and English / हिंदी / मराठी.

| Part | Technology |
|---|---|
| Mobile / web app | Expo SDK 58 (React Native 0.88, expo-router, TypeScript) |
| Backend API | Python 3.11 + FastAPI + Uvicorn |
| Database | MongoDB Community Server (local) |

---

## 1. Folder Structure
```
KrishiSetu/
├── README.md                     ← this file
├── backend/
│   ├── server.py                 ← all API routes, auth, bookings, handover, admin
│   ├── requirements-local.txt    ← Python packages for local Windows setup
│   ├── requirements.txt          ← full freeze used by the cloud environment
│   ├── .env.example              ← copy to .env and fill in
│   └── tests/                    ← automated API tests (pytest)
├── frontend/
│   ├── app/
│   │   ├── _layout.tsx           ← app root (providers, fonts)
│   │   └── index.tsx             ← all screens: login, home, bookings, manage, admin, profile
│   ├── src/
│   │   ├── api.ts                ← API client (reads EXPO_PUBLIC_BACKEND_URL)
│   │   ├── auth-context.tsx      ← login session
│   │   ├── i18n.ts               ← English / Hindi / Marathi text
│   │   ├── theme.ts              ← colours and design tokens
│   │   └── utils/storage/        ← on-device storage
│   ├── assets/                   ← icons, splash image
│   ├── app.json                  ← Expo configuration
│   ├── package.json / yarn.lock  ← exact JavaScript dependency versions
│   └── .env.example              ← copy to .env
└── memory/PRD.md                 ← project report (architecture, DB, workflows, tests)
```

---

## 2. Software to Install (one time)

| Software | Version | Download |
|---|---|---|
| Node.js | **24.x LTS** (tested on 24.19; 20.19+ also works) – includes npm 10+ | https://nodejs.org |
| Yarn (classic) | **1.22.22** | installed in step 4 |
| Python | **3.11.x** (tick "Add Python to PATH" in the installer) | https://www.python.org/downloads/windows/ |
| MongoDB Community Server | **7.0 or 8.0** (tick "Install MongoDB as a Service") | https://www.mongodb.com/try/download/community |
| MongoDB Compass (optional, to view data) | latest | included with the MongoDB installer |
| Git (optional) | latest | https://git-scm.com |
| Expo Go app on your phone (optional) | the version that supports **SDK 58** | Play Store / App Store |

Check the installs in **Command Prompt** or **PowerShell**:
```powershell
node -v        # v24.x
npm -v         # 10.x or newer
python --version   # Python 3.11.x
mongod --version   # db version v7.x / v8.x  (if not found, it is still fine when the service is running)
```

---

## 3. Database Setup (MongoDB)

1. Install MongoDB Community Server with **"Install MongoDB as a Service"** ticked. It then starts automatically at `mongodb://localhost:27017`.
2. Check that it is running: press `Win + R` → `services.msc` → **MongoDB Server** should say *Running*. If it doesn't, start it, or run in an **Administrator** terminal:
   ```powershell
   net start MongoDB
   ```
3. You don't need to create the database by hand, and **there are no migration scripts**. When the backend starts for the first time it automatically:
   - creates the `krishisetu` database (the name comes from `DB_NAME`) and its collections `users`, `equipment`, `bookings` and `handovers`
   - creates the indexes (unique email, booking lookups)
   - adds 6 starter equipment listings and the demo accounts whose passwords you set in `.env` (they are only added if missing, so restarting is safe)
4. All data you create (new users, listings, bookings, handovers) is saved permanently in your local MongoDB. Open **MongoDB Compass** → connect to `mongodb://localhost:27017` → database `krishisetu` to see it.

---

## 4. Backend Setup (Terminal 1)

```powershell
cd KrishiSetu\backend

# create and activate a virtual environment
python -m venv venv
venv\Scripts\activate
# (PowerShell: if activation is blocked, first run:  Set-ExecutionPolicy -Scope CurrentUser RemoteSigned)

# install the Python packages
python -m pip install --upgrade pip
pip install -r requirements-local.txt

# create your settings file
copy .env.example .env
```

Open `backend\.env` in Notepad and set the values:
```
MONGO_URL=mongodb://localhost:27017
DB_NAME=krishisetu
JWT_SECRET=<paste the output of the command below>
CORS_ORIGINS=http://localhost:8081,http://127.0.0.1:8081
SEED_ADMIN_PASSWORD=<choose a password>
SEED_OWNER_PASSWORD=<choose a password>
SEED_FARMER_PASSWORD=<choose a password>
```
Make a secure JWT secret with:
```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```
> If you downloaded the code from Emergent and a `backend\.env` already exists, **replace it** with the file above. The old one points to the cloud database.

Start the backend:
```powershell
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```
Check it: open http://localhost:8001/api/ in your browser. You should get a JSON reply. API docs: http://localhost:8001/docs

---

## 5. Frontend Setup (Terminal 2)

```powershell
cd KrishiSetu\frontend

# install Yarn 1.22.22 (the project's package manager)
npm install -g yarn@1.22.22

# install the exact dependency versions from yarn.lock
# (--ignore-scripts skips a cloud-only pre-install guard script)
yarn install --frozen-lockfile --ignore-scripts

# create your settings file
copy .env.example .env
```

> If a `frontend\.env` already exists from the download, delete it and use `.env.example`. The old one contains cloud preview addresses.

`frontend\.env` must contain **only**:
```
EXPO_PUBLIC_BACKEND_URL=http://localhost:8001
```

Start the app:
```powershell
npx expo start --clear
```
- Press **`w`** to open it in your browser at **http://localhost:8081**. This is the easiest way to present it on the laptop.
- Press `Ctrl + C` to stop.

### Run on your Android phone (Expo Go)
1. Connect the phone and the laptop to the **same Wi-Fi**.
2. Find the laptop's IP: run `ipconfig` and note the **IPv4 Address** (for example `192.168.1.25`).
3. In `frontend\.env` set `EXPO_PUBLIC_BACKEND_URL=http://192.168.1.25:8001`.
4. In `backend\.env` add the phone origin, or use `CORS_ORIGINS=*` for development.
5. Let port 8001 through Windows Firewall (run once in an Administrator PowerShell):
   ```powershell
   netsh advfirewall firewall add rule name="KrishiSetu API" dir=in action=allow protocol=TCP localport=8001
   ```
6. Restart both terminals, run `npx expo start --clear` and scan the QR code with **Expo Go**.

---

## 6. Local URLs and CORS Summary
| What | URL |
|---|---|
| Backend API base | `http://localhost:8001/api` |
| API docs (Swagger) | `http://localhost:8001/docs` |
| App in browser | `http://localhost:8081` |
| MongoDB | `mongodb://localhost:27017` → database `krishisetu` |

- The app calls `EXPO_PUBLIC_BACKEND_URL + "/api/..."`, so don't put `/api` in the `.env` value.
- CORS is set by `CORS_ORIGINS` in `backend\.env` (a comma-separated list, or `*`).
- After changing any `.env`, restart that terminal. For the frontend use `npx expo start --clear`.

---

## 7. Logging In and Checking Every Feature

The login screen has **Farmer / Owner / Admin** buttons. They fill in the demo email; then type the password you set in `backend\.env`.

| Role | Email | Password |
|---|---|---|
| Admin | admin@krishisetu.app | value of `SEED_ADMIN_PASSWORD` |
| Owner | owner@krishisetu.app | value of `SEED_OWNER_PASSWORD` |
| Farmer | farmer@krishisetu.app | value of `SEED_FARMER_PASSWORD` |
| Farmer 2 (handover demo) | farmer2@krishisetu.app | value of `SEED_FARMER_PASSWORD` |

You can also create new Farmer or Owner accounts with **Create account**.

Demo checklist:
1. **Farmer**: search and filter equipment → open a listing → pick dates on the calendar → *Send booking request*.
2. **Owner** → *Manage*: add equipment, approve the request, start and complete the rental.
3. **Date clash**: approved days show greyed on the calendar for other farmers; overlapping requests are refused.
4. **Handover**: Farmer and Farmer 2 book back-to-back dates → Owner approves both → Owner taps *Authorize handover* → Farmer: *Confirm handover* → Farmer 2: *Confirm receipt*.
5. **Admin** → *Overview*: platform statistics; *Manage*: all equipment.
6. **Profile** → switch between English / हिंदी / मराठी.

---

## 8. Running the Automated Tests (optional)
With the backend running, in Terminal 1 (venv active):
```powershell
set EXPO_PUBLIC_BACKEND_URL=http://localhost:8001
python -m pytest tests -q
```
The tests sign in with the demo accounts, so the `SEED_*` passwords must be `Admin@123`, `Owner@123` and `Farmer@123`, or edit the passwords at the top of the test files to match yours. The tests add `TEST_` records to the database.

---

## 9. Troubleshooting
| Problem | Fix |
|---|---|
| `KeyError: 'JWT_SECRET'` or `'MONGO_URL'` | `backend\.env` is missing or incomplete. Copy it from `.env.example`. |
| `ServerSelectionTimeoutError` | MongoDB isn't running. Run `net start MongoDB` (as Administrator). |
| App shows "Backend URL is not configured" | Create `frontend\.env` and restart with `npx expo start --clear`. |
| Login fails with "Invalid email or password" | The demo user was created with the passwords set at first start. Use those, or delete the user in Compass and restart the backend. |
| Phone can't reach the backend | Use the laptop IPv4 address (not localhost), the same Wi-Fi, and the firewall rule from step 5. |
| `yarn` not recognised | Close and reopen the terminal after `npm install -g yarn@1.22.22`. |
| Expo Go says "incompatible SDK" | Update Expo Go from the Play Store, or use the browser (`w`). |

## 10. Security Notes
- **Important:** a code download from Emergent may include `backend\.env` and `frontend\.env` with cloud settings. Keep the GitHub repository **private**, and replace those files with the `.env.example` versions on your laptop.
- No passwords, API keys or secrets are stored in the source code. Everything comes from `.env` files, which you should never share or upload.
- Passwords are stored as bcrypt hashes, and logins use signed JWT tokens.
