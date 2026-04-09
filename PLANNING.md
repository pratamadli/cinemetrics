# CineMetrics — Project Planning

> Take Home Assessment — M+Software Mid-Level Frontend Developer
> Deadline: Sabtu, 11 April 2026 pukul 16:00

---

## 📌 App Overview

**CineMetrics** adalah platform publik analitik perfilman berbasis data TMDB (The Movie Database).
User bisa login, explore data film, menganalisis tren perfilman global, dan berinteraksi dengan konten sesuai role masing-masing.

> "Platform analytics untuk mengeksplorasi dan menganalisis data perfilman global"

---

## 🛠️ Tech Stack

| Kebutuhan | Package |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| UI Components | shadcn/ui |
| State Management | Zustand |
| Data Fetching | TanStack Query |
| Chart | Recharts |
| Table | TanStack Table |
| Auth/Session | js-cookie |
| Icons | Lucide React |
| Linting | ESLint + eslint-config-next + @typescript-eslint |
| Testing | Vitest + React Testing Library |
| Package Manager | npm |

---

## 🔌 API

**TMDB (The Movie Database)**
- Base URL: `https://api.themoviedb.org/3`
- Auth: API Key via header atau query param
- Env variable: `NEXT_PUBLIC_TMDB_API_KEY`

### Endpoints yang Dipakai

```
# Trending movies (dashboard)
GET /trending/movie/week

# List movies (tabel)
GET /discover/movie?sort_by=popularity.desc&page=1

# Detail movie (modal)
GET /movie/{id}

# List genre (filter)
GET /genre/movie/list

# Search movie
GET /search/movie?query={keyword}

# Error test (invalid ID)
GET /movie/999999999
```

### Image URL Format
```
https://image.tmdb.org/t/p/w500{poster_path}
https://image.tmdb.org/t/p/original{backdrop_path}
```

---

## 👤 Roles & Access

### Role Overview

| | Admin | Critic | Viewer (Guest) |
|---|---|---|---|
| Login required | ✅ | ✅ | ❌ |
| Dashboard | ✅ Full | ✅ Terbatas | ❌ |
| Films Page | ✅ Full | ✅ Full | ✅ Terbatas |
| Detail Modal | ✅ | ✅ | ✅ |
| Tulis Review | ✅ | ✅ | ❌ |
| Edit/Delete Review | ✅ Semua | ✅ Milik sendiri | ❌ |
| Lihat Review | ✅ | ✅ | ✅ |
| Favorite | ✅ | ✅ | ✅ (cookies) |
| Filter & Sort | ✅ | ✅ | ❌ |
| User Management | ✅ | ❌ | ❌ |
| Error Simulator | ✅ | ❌ | ❌ |

### Dummy Credentials

```ts
// src/constants/users.ts
export const DUMMY_USERS = [
  {
    id: 1,
    name: "Admin User",
    email: "admin@cinemetrics.io",
    password: "admin123",
    role: "admin",
    avatar: "AU",
    status: "active"
  },
  {
    id: 2,
    name: "John Critic",
    email: "critic@cinemetrics.io",
    password: "critic123",
    role: "critic",
    avatar: "JC",
    status: "active"
  }
  // Viewer = guest, tidak perlu login
]
```

### Route Access Matrix

| Route | Admin | Critic | Viewer (Guest) |
|---|---|---|---|
| `/login` | ✅ | ✅ | ✅ |
| `/dashboard` | ✅ | ✅ Terbatas | ❌ → `/films` |
| `/films` | ✅ | ✅ | ✅ |
| `/films/[id]` | ✅ | ✅ | ✅ |
| `/favorites` | ✅ | ✅ | ✅ |
| `/users` | ✅ | ❌ → `/dashboard` | ❌ → `/films` |

---

## 📋 Use Cases

### UC-01: Login
- **Aktor:** Admin, Critic
- **Flow:**
  1. Buka `/login`
  2. Input email & password
  3. Validasi ke dummy credentials
  4. Admin → redirect `/dashboard`
  5. Critic → redirect `/films`
  6. Gagal → tampil inline error message
- **Alt:** Jika sudah login → redirect sesuai role

### UC-02: Logout
- **Aktor:** Admin, Critic
- **Flow:**
  1. Klik logout di navbar
  2. Session dihapus dari cookies
  3. Redirect ke `/login`

### UC-03: Lihat Dashboard
- **Aktor:** Admin (full), Critic (terbatas)

| Widget | Admin | Critic |
|---|---|---|
| KPI — Total trending films | ✅ | ✅ |
| KPI — Highest rated film | ✅ | ✅ |
| KPI — Most popular genre | ✅ | ✅ |
| KPI — Total upcoming films | ✅ | ✅ |
| KPI — Total budget/revenue | ✅ | ❌ |
| Bar chart top 10 by rating | ✅ | ✅ |
| Pie chart distribusi genre | ✅ | ✅ |
| Line chart trend popularitas | ✅ | ❌ |
| Filter by genre & tahun | ✅ | ✅ |
| KPI card clickable → films | ✅ | ✅ |
| Error Simulator | ✅ | ❌ |

### UC-04: Lihat Daftar Film
- **Aktor:** Admin, Critic, Viewer

| Fitur | Admin | Critic | Viewer |
|---|---|---|---|
| Lihat tabel film | ✅ | ✅ | ✅ |
| Search by judul | ✅ | ✅ | ✅ |
| Filter by genre | ✅ | ✅ | ❌ |
| Filter by tahun | ✅ | ✅ | ❌ |
| Sort by rating | ✅ | ✅ | ❌ |
| Sort by popularity | ✅ | ✅ | ❌ |
| Pagination | ✅ | ✅ | ✅ |
| Favorite button | ✅ | ✅ | ✅ |

### UC-05: Lihat Detail Film
- **Aktor:** Admin, Critic, Viewer
- **Flow:** Klik baris film di tabel → modal detail terbuka

| Info | Admin | Critic | Viewer |
|---|---|---|---|
| Poster & backdrop | ✅ | ✅ | ✅ |
| Judul, tagline, sinopsis | ✅ | ✅ | ✅ |
| Genre, runtime, release date | ✅ | ✅ | ✅ |
| Rating & vote count | ✅ | ✅ | ✅ |
| Budget vs Revenue | ✅ | ❌ | ❌ |
| Status produksi | ✅ | ✅ | ✅ |
| Lihat semua review | ✅ | ✅ | ✅ |
| Tulis review | ✅ | ✅ | ❌ |
| Favorite button | ✅ | ✅ | ✅ |

### UC-06: Tulis Review & Rating
- **Aktor:** Admin, Critic
- **Precondition:** User sudah login, buka detail film
- **Flow:**
  1. Scroll ke section Reviews di detail modal
  2. Klik "Write a Review"
  3. Isi form: star rating (1–5), judul review, isi review
  4. Submit → review muncul di list
  5. Disimpan di Zustand + localStorage
- **Validasi:**
  - Rating wajib diisi
  - Judul wajib diisi
  - Isi review minimal 10 karakter
  - 1 user hanya bisa 1 review per film

### UC-07: Edit Review
- **Aktor:** Admin (semua review), Critic (review sendiri)
- **Flow:** Klik Edit → form terbuka dengan data existing → update → submit

### UC-08: Delete Review
- **Aktor:** Admin (semua review), Critic (review sendiri)
- **Flow:** Klik Delete → confirmation dialog → confirm → dihapus dari list & localStorage

### UC-09: Mark / Unmark Favorite
- **Aktor:** Admin, Critic, Viewer
- **Flow:**
  1. Klik icon ⭐ di tabel atau detail modal
  2. Film disimpan ke cookies
  3. Icon berubah filled ⭐
  4. Klik lagi → remove dari favorites
  5. Persist setelah refresh (cookies)

```ts
// Struktur data favorites di cookies
[
  { id: 550, title: "Fight Club", poster_path: "...", rating: 8.4 },
  { id: 238, title: "The Godfather", poster_path: "...", rating: 9.2 }
]
```

### UC-10: Lihat Halaman Favorites
- **Aktor:** Admin, Critic, Viewer
- **Flow:**
  1. Klik icon ⭐ di navbar → `/favorites`
  2. Tampil grid film yang difavoritkan
  3. Klik film → buka detail modal
  4. Bisa remove dari favorites langsung

### UC-11: User Management (Admin only)
- **Aktor:** Admin
- **Flow:**
  1. Masuk `/users`
  2. Tampil tabel dummy users
  3. Search by nama/email
  4. Filter by role
  5. Toggle status Active/Inactive

### UC-12: Error Simulator (Admin only)
- **Aktor:** Admin
- **Flow:**
  1. Klik "Simulate Error" di dashboard
  2. Dropdown muncul dengan opsi:
     - 404 → fetch film tidak ada
     - 401 → API key invalid
     - Network Error → URL tidak valid
     - Empty State → return data kosong
  3. Trigger fetch → tampil error UI proper:
     - Icon error + pesan + status code
     - Tombol Retry
     - Tombol Dismiss

### UC-13: Unauthorized Access
| Kondisi | Redirect |
|---|---|
| Viewer akses `/dashboard` | → `/films` |
| Viewer akses `/users` | → `/films` |
| Critic akses `/users` | → `/dashboard` |
| Guest akses protected route | → `/login` |
| Belum login akses dashboard | → `/login` |

### UC-14: Dark / Light Mode Toggle
- **Aktor:** Semua
- **Flow:** Klik toggle di navbar → theme berubah → simpan di localStorage → persist setelah refresh

---

## 🗂️ Folder Structure (Atomic Design)

```
src/
├── app/
│   ├── (auth)/
│   │   └── login/
│   │       └── page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   ├── films/
│   │   │   └── page.tsx
│   │   ├── favorites/
│   │   │   └── page.tsx
│   │   └── users/
│   │       └── page.tsx
│   ├── layout.tsx
│   └── not-found.tsx
│
├── components/
│   ├── atoms/
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.types.ts
│   │   │   └── index.ts
│   │   ├── Input/
│   │   ├── Badge/
│   │   ├── Avatar/
│   │   ├── Spinner/
│   │   ├── Label/
│   │   └── Icon/
│   │
│   ├── molecules/
│   │   ├── FormField/
│   │   ├── SearchBar/
│   │   ├── KPICard/
│   │   ├── FilmCard/
│   │   ├── FavoriteButton/
│   │   ├── FilterDropdown/
│   │   ├── StarRating/
│   │   └── NavItem/
│   │
│   ├── organisms/
│   │   ├── LoginForm/
│   │   ├── Sidebar/
│   │   ├── Navbar/
│   │   ├── FilmsTable/
│   │   ├── FilmDetailModal/
│   │   ├── ReviewForm/
│   │   ├── ReviewList/
│   │   ├── ChartSection/
│   │   ├── KPISection/
│   │   ├── UserTable/
│   │   └── ErrorSimulator/
│   │
│   ├── templates/
│   │   ├── AuthTemplate/
│   │   └── DashboardTemplate/
│   │
│   └── pages/
│       ├── LoginPage/
│       ├── DashboardPage/
│       ├── FilmsPage/
│       ├── FavoritesPage/
│       └── UsersPage/
│
├── hooks/
│   ├── useAuth.ts
│   ├── useFilms.ts
│   ├── useFilmDetail.ts
│   ├── useFavorites.ts
│   └── useReviews.ts
│
├── lib/
│   ├── api/
│   │   └── tmdb.ts
│   └── auth/
│       └── session.ts
│
├── store/
│   ├── authStore.ts
│   ├── favoriteStore.ts
│   └── reviewStore.ts
│
├── types/
│   ├── auth.types.ts
│   ├── film.types.ts
│   └── review.types.ts
│
└── constants/
    ├── users.ts
    └── roles.ts
```

---

## 🧪 Testing Plan (Vitest)

| Area | Test Case |
|---|---|
| Auth | Login valid, login invalid, redirect by role |
| useAuth hook | Session tersimpan, logout clear session |
| useFavorites hook | Add favorite, remove favorite, persist di cookies |
| Role guard | Viewer redirect dari dashboard, Critic redirect dari users |
| FilmsTable | Render tabel, search filter data |
| ReviewForm | Validasi form, submit review |
| ErrorSimulator | Trigger error, tampil error UI |

---

## 🔍 ESLint Config

```json
{
  "extends": [
    "next/core-web-vitals",
    "plugin:@typescript-eslint/recommended"
  ],
  "rules": {
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/no-unused-vars": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

---

## 📅 Timeline (Realistis — Sambil Kerja Kantor)

| Waktu | Task |
|---|---|
| **Kamis Malam (3 jam)** | |
| 1 jam | Setup project + install dependencies + folder structure |
| 1 jam | Auth — login page, dummy credentials, session, route guard |
| 1 jam | Layout — Sidebar, Navbar, DashboardTemplate |
| **Jumat Siang (1 jam)** | |
| 1 jam | Koneksi TMDB API + TanStack Query setup + types |
| **Jumat Malam (3 jam)** | |
| 1.5 jam | Dashboard — KPI cards + Bar & Pie chart |
| 1.5 jam | Films page — tabel + search + pagination |
| **Sabtu (6 jam, deadline 16:00)** | |
| 10:00 – 11:00 | Film detail modal |
| 11:00 – 12:00 | Filter, sort, reactive chart |
| 12:00 – 13:00 | Favorites (cookies) + halaman favorites |
| 13:00 – 14:00 | Error simulator + dark/light mode |
| 14:00 – 15:00 | ESLint cleanup + basic Vitest |
| 15:00 – 16:00 | README + final push ke GitHub |

### ⚠️ Prioritas Kalau Waktu Mepet

```
WAJIB:
1. ✅ Auth + Login
2. ✅ Dashboard + Chart
3. ✅ Films Table + Detail Modal
4. ✅ Error Handling

NILAI PLUS (kerjakan kalau ada waktu):
5. ⭐ Favorites
6. ⭐ Filter & Sort
7. ⭐ Review & Rating
8. ⭐ Dark/Light mode
9. ⭐ Vitest test cases
10. ⭐ User Management
```

---

## 📦 Setup Commands

```bash
# 1. Create project
npx create-next-app@latest cinemetrics --typescript --tailwind --eslint --app --src-dir

# 2. Install dependencies
npm install zustand @tanstack/react-query @tanstack/react-table recharts js-cookie lucide-react
npm install @tanstack/react-query-devtools

# 3. Install shadcn/ui
npx shadcn-ui@latest init

# 4. Install types
npm install -D @types/js-cookie

# 5. Install testing
npm install -D vitest @vitejs/plugin-react @testing-library/react @testing-library/jest-dom jsdom

# 6. Install ESLint plugins
npm install -D @typescript-eslint/eslint-plugin @typescript-eslint/parser
```

---

## 🌐 Environment Variables

```env
# .env.local
NEXT_PUBLIC_TMDB_API_KEY=your_tmdb_api_key_here
NEXT_PUBLIC_TMDB_BASE_URL=https://api.themoviedb.org/3
NEXT_PUBLIC_TMDB_IMAGE_BASE_URL=https://image.tmdb.org/t/p
```

---

## 📝 README Template (untuk deliverable)

```md
# CineMetrics

Platform analitik perfilman global berbasis data TMDB.

## How to Run

1. Clone repository
   git clone git@github.com-pratamadli:pratamadli/cinemetrics.git

2. Install dependencies
   npm install

3. Setup environment variables
   cp .env.example .env.local
   # Isi NEXT_PUBLIC_TMDB_API_KEY dengan API key kamu

4. Run development server
   npm run dev

5. Open http://localhost:3000

## Test Credentials

| Role | Email | Password |
|---|---|---|
| Admin | admin@cinemetrics.io | admin123 |
| Critic | critic@cinemetrics.io | critic123 |
| Viewer | - | (akses langsung tanpa login) |

## Environment Variables

| Variable | Description |
|---|---|
| NEXT_PUBLIC_TMDB_API_KEY | API key dari TMDB |
| NEXT_PUBLIC_TMDB_BASE_URL | Base URL TMDB API |
| NEXT_PUBLIC_TMDB_IMAGE_BASE_URL | Base URL image TMDB |

## Architecture

- Next.js 14 App Router dengan Atomic Design pattern
- Zustand untuk state management (auth, favorites, reviews)
- TanStack Query untuk data fetching & caching
- TanStack Table untuk tabel dengan sort, filter, pagination
- Recharts untuk visualisasi data
- js-cookie untuk persist favorites

## Trade-offs

- Auth menggunakan dummy data (tidak ada backend) — cukup untuk demo
- Reviews disimpan di localStorage — tidak persist antar device
- Favorites disimpan di cookies — persist per browser
```

---

## 🔗 Git Setup

```bash
# Clone dengan akun pribadi (pratamadli)
git clone git@github.com-pratamadli:pratamadli/cinemetrics.git

# Set identitas lokal
git config user.name "pratamadli"
git config user.email "adlipratama09@gmail.com"

# Push
git add .
git commit -m "feat: initial setup"
git push origin main
```

---

*Generated from planning session — Claude.ai*
