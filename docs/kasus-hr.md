# Kasus pembanding: mini HR appraisal berbobot

Kasus yang sama dikerjakan di Odoo ([odoo-lab](https://github.com/Jimsipelaut/odoo-lab)) dan ERPNext ([erpnext-lab](https://github.com/Jimsipelaut/erpnext-lab)), biar perbandingannya apple-to-apple. Semua data dummy buatan sendiri.

## Kebutuhan

- **Karyawan**: nama, jabatan, divisi, atasan langsung.
- **Periode appraisal**: nama periode, tanggal mulai, tenggat pengisian, status (draft / berjalan / terkunci).
- **Indikator KPI per jabatan**: nama indikator, bobot persen. Total bobot per jabatan harus 100.
- **Penilaian**: per karyawan per periode, tiap indikator dinilai atasan (skala 0–100), karyawan bisa isi self-assessment/komentar sebelum dinilai.
- **Skor akhir**: jumlah (nilai × bobot) / 100, dihitung otomatis, rumusnya kelihatan transparan.
- **Hak akses**: karyawan hanya lihat nilainya sendiri; atasan lihat bawahan langsungnya; HR/admin lihat semua.
- **Alur status**: draft → diajukan → terkunci. Yang sudah terkunci tidak bisa diubah kecuali dibuka lagi oleh HR/admin.

## Yang dicatat buat perbandingan

- Cara bikin model/DocType dan relasinya.
- Cara bikin view form/list dan hak akses per peran.
- Cara hitung skor berbobot (computed field, onchange, atau server script).
- Workflow/approval dan penguncian data.
- Laporan/rekap per periode.
- Kemudahan deploy lokal dan lisensi (Odoo Community LGPL, ERPNext GPLv3).
