# Changelog

## [1.0.1] - Security & Reproducibility Hardening
- Pin runtime Node.js `20.11.1` via `.nvmrc`
- Pin `express@4.18.2` dan commit `package-lock.json`
- Tambahkan 4-job GitHub Actions CI (`build`, `security-audit`, `docker-build`, `reproducible-check`) dan Dependabot
- Tambah dokumentasi studi kasus isolasi container dan triase keamanan dependensi
