# Studi Kasus 1 — Solusi Konflik Dependensi ("Dependency Hell")

**Disusun oleh:** Gabriel Putra Syahbani Hidayahtullah (E41251254)

## Skenario Masalah
Dua layanan produksi berjalan di satu server fisik yang sama namun memiliki kebutuhan versi library inti yang saling bertabrakan (*breaking change*):
- `service-a` membutuhkan `libX@1.x` (mis. `1.4.0`)
- `service-b` membutuhkan `libX@2.x` (mis. `2.1.0`)

## Langkah 1 — Identifikasi Konflik
```bash
cd service-a && npm ls libX   # -> libx@1.4.0
cd service-b && npm ls libX   # -> libx@2.1.0 (incompatible major API)
```

## Langkah 2 — Perbandingan Strategi & Keputusan Arsitektur
```text
                   +---------------------------+
                   | Host Server (Docker Host) |
                   +-------------+-------------+
                                 |
          +----------------------+----------------------+
          |                                             |
+---------v----------+                       +----------v---------+
|  Container A       |                       |  Container B       |
|  node:20.11.1      |                       |  node:20.11.1      |
|  libX@1.4.0        |                       |  libX@2.1.0        |
|  Port 3001         |                       |  Port 3002         |
+--------------------+                       +--------------------+
```

| Strategi | Kelebihan | Kekurangan / Trade-off | Keputusan |
|----------|-----------|------------------------|-----------|
| **Isolasi Container (Docker per Service)** | Isolasi dependency tree 100%, upgrade service independen, bebas konflik runtime | Overhead image/memory container sedikit lebih besar | **DIPILIH** |
| Monorepo + npm Workspaces | Berbagi tooling lint/test mudah, tetap bisa nested `node_modules` | Masih rentan hoisting/duplikasi versi & deployment tetap perlu dipisah | Alternatif kedua |
| Dependency Resolution (`overrides`) | Memaksa 1 versi tunggal | Berisiko crash runtime karena `libX@1.x` vs `2.x` memiliki breaking change | Ditolak |

Konfigurasi lengkap Dockerfile terisolasi dan `docker-compose.yml` tersimpan pada folder `studi-kasus-1/`.
