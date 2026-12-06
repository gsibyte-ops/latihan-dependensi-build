# Latihan Dependensi & Build (Pertemuan 13)

**Mahasiswa:** Gabriel Putra Syahbani Hidayahtullah (E41251254 — Kelas D)

## Prasyarat
- Node.js >= 20.x (lihat `.nvmrc`: `20.11.1`)
- npm (bundled dengan Node.js)
- Docker (untuk build container multi-stage)

## Setup & Menjalankan
```bash
npm ci
npm run build
npm start
```
Buka `http://localhost:3000`.

## CI/CD Pipeline
Workflow GitHub Actions (`.github/workflows/ci.yml`) menjalankan 4 job:
1. **build** — lint, test, build menggunakan `npm ci` & versi Node dari `.nvmrc`
2. **security-audit** — `npm audit --audit-level=high` (`needs: build`)
3. **docker-build** — build image multi-stage dengan Docker Buildx (`needs: build`)
4. **reproducible-check** — jalankan `npm ci` dua kali dan verifikasi checksum SHA-256 `node_modules/` identik (`needs: build`)
