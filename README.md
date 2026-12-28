# erpnext-lab

Lab belajar ERPNext/Frappe, sekalian bahan perbandingan dengan Odoo di repo sebelah: [odoo-lab](https://github.com/Jimsipelaut/odoo-lab).

Kasus yang dikerjakan di dua-duanya sama: **mini HR appraisal berbobot** — karyawan, atasan langsung, indikator KPI dengan bobot, self-assessment, lalu skor akhir. Spesifikasinya ada di [docs/kasus-hr.md](docs/kasus-hr.md). Data yang dipakai dummy buatan sendiri, bukan data perusahaan mana pun.

## Cara jalan (lokal)

Ada dua jalur, jangan ketuker:

1. **Lihat-lihat UI saja** — demo `pwd.yml` dari [frappe_docker](https://github.com/frappe/frappe_docker). Ini demo sekali pakai: resmi dinyatakan tidak bisa dipasangi custom app dan bukan fondasi buat migrasi. Pakai cuma buat eksplorasi modul HR bawaan, lalu matikan.
2. **Custom app** — pakai jalur development: bench, atau frappe_docker compose + override. Custom app hasil lab ditaruh di folder `apps/` repo ini.

Prasyarat: Docker + Compose v2 + git.

Catatan: di laptop RAM 16 GB, jalankan satu stack dalam satu waktu. ERPNext demo saja sudah banyak container (backend, frontend, websocket, queue, scheduler, MariaDB, 2× Redis), jadi matikan Odoo dulu sebelum naikkan ERPNext, begitu juga sebaliknya.

## Struktur

```
erpnext-lab/
├── apps/            # custom app Frappe ditaruh di sini
└── docs/
    └── kasus-hr.md  # spesifikasi kasus mini appraisal
```

Perbandingan Odoo vs ERPNext ditulis di repo sebelah: [odoo-lab/docs/perbandingan.md](https://github.com/Jimsipelaut/odoo-lab/blob/main/docs/perbandingan.md).

## Rencana

1. Eksplorasi UI HR lewat demo `pwd.yml`, catat beda konsep DocType vs model Odoo.
2. Setup jalur development (bench/compose), buat DocType indikator + appraisal yang sama seperti di Odoo.
3. Tulis perbandingannya di repo odoo-lab.
