# Studi Kasus 3 — Penanganan Dependensi Usang & Rentan Keamanan

## Skenario
`npm audit` melaporkan 12 kerentanan (3 Critical, 4 High, 3 Moderate, 2 Low). Menjalankan `npm audit fix --force` secara langsung berisiko meng-upgrade versi major (*breaking changes*) tanpa pengujian memadai.

## 1. Tabel Klasifikasi Vulnerability (Contoh Triase Terstruktur)
| Paket | Severity | Jalur Dependensi | Fix Non-Breaking? | Prioritas |
|-------|----------|------------------|-------------------|-----------|
| `lodash` | Critical (2 CVE) | Direct / Transitive | Ya (patch `4.17.21`) | **P1 — Segera** |
| `semver-parser` | Critical (1 CVE) | Transitive | Tidak (major bump) | **P1 — Uji Branch** |
| `follow-redirects` | High (2 CVE) | `express -> ...` | Ya | **P2 — Minggu ini** |
| `qs` / `body-parser` | High (2 CVE) | Direct via `express` | Ya | **P2 — Minggu ini** |
| Paket dev (`glob`, `minimist`) | Moderate/Low (5 CVE) | `devDependencies` | Ya | **P3 — Dependabot PR** |

## 2. Rencana Perbaikan Bertahap (7 Langkah)
1. Kelompokkan temuan berdasarkan severity & jenis keterpaparan (runtime produksi vs dev-only).
2. Prioritaskan **Critical & High** yang memengaruhi endpoint publik.
3. Buat branch terpisah (`fix/security-audit-deps`), dilarang langsung di `main`.
4. Jalankan `npm audit fix` (hanya pembaruan semver non-breaking) lalu jalankan seluruh unit/integration test.
5. Untuk paket yang memerlukan upgrade major (breaking change), baca CHANGELOG resmi, sesuaikan kode aplikasi, dan jalankan uji regresi penuh.
6. Aktifkan `.github/dependabot.yml` mingguan agar kerentanan baru tertangani bertahap via PR otomatis.
7. Catat seluruh pembaruan keamanan di `CHANGELOG.md` dan deskripsi Pull Request.
