# جامعة الكثور الإسلامية — Al-Kauthar LMS

Trilingual (Myanmar · Arabic · English) school management & LMS for **جامعة الكثور الإسلامية**.

## Two versions in this repo

| Folder | Stack | Status |
|--------|-------|--------|
| **`frontend/`** | HTML + Tailwind CDN + JavaScript | **Phase 1 — matches your spec** |
| **`src/`** (root) | Next.js 15 + TypeScript | Prototype / future backend integration |

### Start Phase 1 frontend (recommended) — **fully offline**

Double-click `frontend/index.html` (no internet needed).

Data can live in **`data/alkauthar-data/`** (visible JSON files) or browser IndexedDB. Admin → **Choose data folder** → pick `D:\Al-Kausar\data`.

```bash
cd frontend
npx serve .   # optional
```

### Start Next.js version (optional)

```bash
npm install
npm run dev
```

## Phase 1 feature checklist

- [x] Home page + language switcher (my / ar / en)
- [x] Arabic → RTL layout automatically
- [x] Student dashboard — lessons & grades
- [x] Teacher dashboard — upload lesson & create quiz (demo UI)
- [x] Admin dashboard — manage students & teachers (demo CRUD)
- [x] Clean modern Islamic theme (emerald + gold)
- [ ] Real login / authentication (phase 2)
- [ ] Backend API & database (phase 2)
- [ ] File upload to server (phase 2)
- [ ] Attendance, fees, parent portal (phase 2+)

See `frontend/README.md` for file structure details.
