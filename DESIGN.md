# DESIGN.md

- **Produk:** Basys3Chess — permainan catur lengkap dengan AI Negamax Alpha-Beta, mouse PS/2 IntelliMouse, dan keluaran SVGA 800×600 @ 60 Hz berbasis VHDL-2008 pada FPGA Digilent Basys 3 (`xc7a35t-1cpg236c`).
- **Pengguna:** Engineer FPGA/digital design, dosen penguji, rekan tim, dan rekruter teknis yang membuka repositori GitHub di desktop maupun HP.
- **Tugas utama:** Memahami pemisahan dua domain clock (`100 MHz` sistem vs `40 MHz` VGA), peran 21 modul RTL, dan hasil verifikasi perangkat keras dalam sekali pandang.
- **Tiga kata sifat:** Presisi, tenang, dapat diverifikasi.
- **Referensi:** Lembar *block diagram* / *interface control document* (ICD) FPGA klasik — garis datar tegas di atas kertas putih, satu batas CDC putus-putus, penamaan pin XDC langsung, tanpa kotak warna pastel pelangi atau bayangan.

## Warna (peran: hex & rasio kontras WCAG 2.2)

Seluruh pasangan teks dan grafik bermakna telah diuji menggunakan `scripts/cek_kontras.py` (`≥ 4,5:1` teks normal AA, `≥ 3:1` SC 1.4.11).

| Peran | Hex | Pemakaian | Kontras Teruji |
| :--- | :--- | :--- | :--- |
| `background` | `#FFFFFF` | Kanvas utama diagram | — |
| `surface` | `#F4F5F3` | Latar cover editorial & panel blok netral | — |
| `teks` | `#141816` | Judul, nama modul, nilai metrik | `17.92:1` di `#FFFFFF`, `16.38:1` di `#F4F5F3` |
| `teks-sekunder` | `#444C48` | Deskripsi, catatan pin, label sinyal | `8.85:1` di `#FFFFFF`, `8.09:1` di `#F4F5F3` |
| `batas` | `#59615D` | Batas blok & panah sinyal netral | `6.38:1` di `#FFFFFF` |
| `aksen-vga` | `#14532D` (tint `#EEF5F0`) | Domain VGA `40 MHz`, `clk_vga_mmcm`, `vga_render` | `9.11:1` di `#FFFFFF`, `8.22:1` di `#EEF5F0` |
| `aksen-sys` | `#1E3A5F` (tint `#EFF4F8`) | Inti catur & AI (`chess_engine`, `cpu_player`) | `11.50:1` di `#FFFFFF`, `10.39:1` di `#EFF4F8` |
| `batas-cdc` | `#9A3412` (tint `#FDF4EE`) | Batas lintas domain clock (`100 MHz ↔ 40 MHz`) | `7.31:1` di `#FFFFFF`, `6.73:1` di `#FDF4EE` |

Aturan **SC 1.4.1**: pemisahan domain tidak hanya dibedakan warna, tetapi juga diberi label teks eksplisit (`Domain 100 MHz`, `Domain 40 MHz`) serta garis putus-putus vertikal khusus batas CDC.

## Tipografi

- **Judul & deskripsi:** `Liberation Sans` (`sentence case`, bobot `700` untuk judul/subjudul dan `400` untuk isi).
- **Nama modul, pin XDC, dan metrik:** `DejaVu Sans Mono` (`font-variant-numeric: tabular-nums`).
- **Skala (`1280×760`):** Judul `30px`, judul domain `14px`, nama modul `12.5px`, rincian & pin `11–12px`.

## Layout

- **Cover (`docs/images/basys3chess_cover.png`):** dua tangkapan layar XSim `800×600` asli (papan & popup `MENU PENGATURAN`) di sisi kanan dengan teks ringkas rata kiri di atas bidang `#F4F5F3`.
- **Diagram arsitektur (`docs/images/arsitektur_sistem.png`):** tiga jalur vertikal berurutan (`I/O Basys 3` → `Domain 100 MHz` → batas CDC → `Domain VGA 40 MHz` → `Output`), plus satu baris ringkas metrik pasca-route Vivado 2026.1.
- **README.md:** judul ringkas (`# Basys3Chess`), cover produk, foto bukti hardware di awal, lalu arsitektur, kontrol, build, hasil implementasi, tim, dan lisensi.

## Hindari

- Blok diagram warna-warni pastel tanpa peran fungsional.
- Latar gelap + neon/glow, dot-grid, eyebrow `ALL CAPS`, badge miring, atau bayangan berlapis pada diagram teknis.
- Judul README bertele-tele seperti judul skripsi/makalah.
- Angka atau klaim tanpa rujukan langsung ke kode RTL, XDC, atau laporan Vivado di repositori.
