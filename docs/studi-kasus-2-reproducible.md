# Studi Kasus 2 — Diagnosis & Perbaikan Build Tidak Reproducible

## Skenario
Build berjalan normal di laptop pengembang, tetapi pipeline CI gagal dengan error `"module not found"`.

## Langkah Diagnosis (5 Langkah Berurutan)
1. **Cek Lockfile (`git ls-files | grep lock`)**: Ditemukan `package-lock.json` belum di-commit atau masuk `.gitignore`, sehingga CI melakukan resolusi ulang dari registry.
2. **Cek Perintah Install di CI**: Workflow memakai `npm install` alih-alih `npm ci`, sehingga versi transitive dependency dapat bergeser atau tidak menghapus paket usang.
3. **Cek Versi Runtime Node**: Tidak terdapat `.nvmrc` dan CI menggunakan runner default (`ubuntu-latest` Node bawaan) yang berbeda dari versi lokal pengembang.
4. **Cek Cache Key CI**: Cache `node_modules` / npm tidak memakai hash `package-lock.json` (`hashFiles('**/package-lock.json')`), menyebabkan cache korup/stale terbaca ulang.
5. **Cek Environment Variable & Case-Sensitivity OS**: Windows tidak membedakan huruf besar-kecil nama file (`require('./User')` untuk `user.js`), sedangkan Linux CI bersifat case-sensitive sehingga memicu `module not found`.

## Diff Perbaikan Standar
```diff
--- a/.github/workflows/ci.yml
+++ b/.github/workflows/ci.yml
       - uses: actions/setup-node@v4
         with:
-          node-version: '18'
+          node-version-file: '.nvmrc'
+          cache: 'npm'
-      - run: npm install
+      - run: npm ci
```
Ditambah commit `package-lock.json` dan file `.nvmrc` (`20.11.1`).
