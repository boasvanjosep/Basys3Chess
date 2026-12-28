# Basys3Chess

Permainan catur dua pemain dan lawan komputer (Negamax Alpha-Beta) berbasis VHDL-2008 pada FPGA Digilent Basys 3, lengkap dengan mouse PS/2 IntelliMouse (dengan fallback tombol papan) dan tampilan SVGA 800×600 @ 60 Hz.

![Tampilan simulasi SVGA 800x600 Basys3Chess](docs/images/basys3chess_cover.png)

| Atribut | Detail |
| :--- | :--- |
| **Board / FPGA** | Digilent Basys 3 (`xc7a35t-1cpg236c`) |
| **Bahasa & Toolchain** | VHDL-2008, Vivado 2026.1 |
| **Clock & Video** | `100 MHz` sistem / `40 MHz` SVGA `800×600 @ 60 Hz` |
| **Kode Sumber** | `21` RTL (`4.967` baris), `5` testbench XSim (`780` baris), `1` XDC (`72` baris / `55` pin IOB) |
| **Laporan Akhir** | [Laporan_Proyek_Akhir_SisdigLan_Kelompok_5.pdf](docs/Laporan_Proyek_Akhir_SisdigLan_Kelompok_5.pdf) (`70` halaman) |
| **Panduan Visual** | [DESIGN.md](DESIGN.md) |

---

## Demo Perangkat Keras

Pengujian langsung pada papan Digilent Basys 3 yang terhubung ke monitor VGA `800×600` dan mouse USB/PS2.

| Menu Pengaturan 9 Opsi (`SW0`) | Petunjuk Langkah Legal (Hint) |
| :---: | :---: |
| ![Demo Menu SW0](docs/images/demo_basys3_menu_sw0.jpg) | ![Demo Hint Legal](docs/images/demo_basys3_hint_legal.jpg) |

| Popup Promosi Pion (`RATU`, `BENT`, `GAJ`, `KUDA`) | Skakmat vs CPU Tingkat 2 (`LoSE` di 7-Segmen) |
| :---: | :---: |
| ![Demo Promosi Pion](docs/images/demo_basys3_promosi_pion.jpg) | ![Demo Skakmat CPU](docs/images/demo_basys3_skakmat_cpu.jpg) |

| *En Passant* (`a5 -> b6`) | Rokade Pendek (`e1-g1`, `h1-f1`) |
| :---: | :---: |
| ![Demo En Passant](docs/images/demo_basys3_enpassant.jpg) | ![Demo Rokade](docs/images/demo_basys3_rokade.jpg) |

| Undo `BTNL` & Baki `DIMAKAN P` (`MOUSE: OK`) | Replay & Animasi (`REPLAY AKTIF`, `LED14/15`) |
| :---: | :---: |
| ![Demo Undo BTNL](docs/images/demo_basys3_undo_sesudah.jpg) | ![Demo Replay Animasi](docs/images/demo_basys3_replay_animasi_led14.jpg) |

| Konfirmasi Menyerah (`SW14`) + `BTNC/BTND` | Fallback Hot-Unplug (`MOUSE: OFF`, `TANPA MOUSE`) |
| :---: | :---: |
| ![Demo Konfirmasi Menyerah](docs/images/demo_basys3_konfirmasi_menyerah_off.jpg) | ![Demo Fault Tolerance Mouse Off](docs/images/demo_basys3_fault_tolerance_mouse_off.jpg) |

---

## Arsitektur & 21 Modul RTL

![Diagram Blok Arsitektur Dua Domain Clock](docs/images/arsitektur_sistem.png)

Sistem terbagi atas dua domain clock:

- **Domain Sistem `100 MHz` (`sys_clk_pin`):** Menjalankan mesin aturan catur (`chess_engine`), AI Negamax Alpha-Beta (`cpu_player` dengan instans bayangan `u_srch`), memori riwayat BRAM (`hist`), jam BCD (`chess_clock`), kalkulator bidak dimakan (`captured_calc`), penerima PS/2 (`ps2_mouse`), serta kendali menu/popup (`menu_ctrl`, `game_ctrl`).
- **Domain Video VGA `40 MHz` (`pix_clk`):** Dibangkitkan langsung dari osilator `100 MHz` lewat primitif `MMCME2_BASE` (`VCO = 800 MHz`, pembagi `20`) di `clk_vga_mmcm.vhd` tanpa file IP `.xci`, menggerakkan sinyal VESA `1056 × 628` dan pipeline perender 6 tahap (`P1..P6`) di `vga_render.vhd`.

### Fitur Permainan

- **Aturan catur penuh:** 6 jenis bidak, rokade raja/menteri, *en passant*, promosi pion ke 4 pilihan lewat popup interaktif, deteksi *skak*, *skakmat*, *pat*, dan *undo* 2 tingkat dengan riwayat hingga 511 langkah.
- **Lawan komputer (`cpu_player`):** Negamax dengan *alpha-beta pruning* pada stack register hingga 8 tingkat. Tingkat 1 memakai kedalaman `2 ply` + variasi derau LFSR 16-bit (`0..15` sentipion); Tingkat 2 memakai kedalaman `4 ply` deterministik.
- **Tampilan SVGA `800×600`:** Papan `512×512` (sprite `20×20` skala 3×), animasi luncur 16 bingkai, 4 kartu panel kanan (giliran/status, jam BCD 8 preset `OFF..60M`, baki 15 bidak dimakan/warna + selisih materi, status `MOUSE: OK/OFF`), dan 4 popup overlay.
- **Mouse PS/2 & fallback:** Inisialisasi 4-byte IntelliMouse (XY, klik kiri/kanan, roda gulir), *keep-alive probe* `0xF4` tiap 1 detik untuk deteksi *hot-unplug/replug*, fallback otomatis ke 3-byte PS/2 maupun mode 5 tombol tekan papan (`MOUSE: OFF`), dan klik menu bebas *hover-override*.

### Struktur Repositori

```text
.
├── DESIGN.md                        # Standar palet WCAG AA, tipografi & diagram
├── LICENSE                          # MIT License
├── README.md
├── constraints/
│   └── basys3_chess_mouse.xdc       # Pemetaan 55 pin IOB Basys 3
├── docs/
│   ├── Laporan_Proyek_Akhir_SisdigLan_Kelompok_5.pdf
│   └── images/                      # Cover, diagram, XSim, Vivado, foto demo (29 aset)
├── rtl/                             # 21 berkas VHDL-2008 (4.967 baris)
├── scripts/
│   ├── setup_vivado.tcl             # Setup proyek Vivado xc7a35tcpg236-1
│   └── run_xsim.ps1                 # Runner PowerShell untuk 4 testbench XSim
└── sim/                             # 5 berkas testbench VHDL-2008 (780 baris)
```

| Domain / Kelompok | Berkas RTL | Baris | Peran |
| :--- | :--- | :---: | :--- |
| **100 MHz — Aturan & AI** | `pseudo_legal.vhd` (226), `chess_engine.vhd` (407), `cpu_player.vhd` (227) | `860` | Validator gerak pipeline 6 tahap (di dalam `u_eng`), FSM catur 21 state (snapshot 293-bit 2 tingkat), Negamax Alpha-Beta |
| **100 MHz — Riwayat & Status** | `hist.vhd` (59), `replay.vhd` (109), `chess_clock.vhd` (113), `captured_calc.vhd` (169), `anim.vhd` (102) | `552` | BRAM `512×14`, ulang tayang, jam BCD, kalkulator baki FSM 64 siklus + kompensasi promosi, interpolasi DSP 3 tingkat |
| **100 MHz — Kendali & Input** | `ps2_mouse.vhd` (666), `menu_ctrl.vhd` (166), `game_ctrl.vhd` (208) | `1.040` | Transceiver PS/2 IntelliMouse 4-byte + *probe* `0xF4`, menu 9 opsi bebas *hover-override*, FSM input hibrida |
| **100 MHz — Clock & Utilitas** | `clk_vga_mmcm.vhd` (76), `debounce.vhd` (43), `bin2bcd.vhd` (57), `seg7_driver.vhd` (70) | `246` | Pembangkit `pix_clk` `40,000 MHz` (`MMCME2_BASE`, `SIM_BYPASS` XSim), peredam pantulan 10 ms, BCD, driver 7-segmen |
| **40 MHz — Video VGA** | `vga_timing.vhd` (42), `piece_rom.vhd` (145), `vga_render.vhd` (1.269) | `1.456` | Pencacah VESA `1056×628`, ROM sprite `20×20` 2-bpp (2× di `u_rnd`), pipeline perender `P1..P6` |
| **Paket & Wrapper** | `chess_pkg.vhd` (210), `top_core.vhd` (536), `top.vhd` (67) | `813` | Tipe papan 256-bit & hitbox `800×600`, interkoneksi modul (`top_core`), wrapper pin fisik (`top`) |

---

## Kontrol Basys 3 & Mouse PS/2

Pemisahan kendali dibuat non-redundan agar tidak terjadi konflik input: saat `MOUSE: OK`, sakelar aksi `SW12..SW14` dinonaktifkan; saat `MOUSE: OFF`, sakelar dan 5 tombol tekan aktif penuh lengkap dengan label tombol di popup.

| Input Fisik | Kondisi / Mode | Fungsi |
| :--- | :--- | :--- |
| **`SW0`** (`V17`) | Selalu aktif | Buka / tutup Menu Pengaturan 9 opsi (`MODE`, `CPU LVL`, `WAKTU`, `TEMA`, `HINT`, `ANIMASI`, `JEDA JAM`, `7-SEGMEN`, `REPLAY`) |
| **`SW12`** (`W2`) | `MOUSE: OFF` | *Undo* (1 langkah di mode 2 pemain, 2 langkah di mode CPU) |
| **`SW13`** (`U1`) | `MOUSE: OFF` | Popup konfirmasi **TAWARAN REMIS?** (`BTNC: YA`, `BTND: TIDAK`) |
| **`SW14`** (`T1`) | `MOUSE: OFF` | Popup konfirmasi **YAKIN MENYERAH?** (`BTNC: YA`, `BTND: TIDAK`) |
| **`SW15`** (`R2`) | Selalu aktif | Reset penuh ke posisi awal |
| **Mouse USB/PS2** | `MOUSE: OK` | Pointer `12×12`; klik kiri pilih/jalan/klik menu & popup; klik kanan batal/tutup promosi/toggle `[CEK PAPAN]`; scroll ubah nilai menu, promosi, atau replay |
| **`BTNL / BTNR / BTND / BTNU`** | `MOUSE: OK` (bermain) | Pintasan papan: `BTNL` = Undo, `BTNR` = Remis, `BTND` = Menyerah / Popup Game Over, `BTNU` = Jeda / Lanjut Jam |
| **`BTNU / BTND / BTNL / BTNR / BTNC`** | `MOUSE: OFF` / menu | Kursor papan & pilih/jalan (`BTNC`), navigasi menu (`BTNU/D` baris, `BTNL/R/C` `< >`), replay, dan konfirmasi popup (`BTNC: YA`, `BTND: TIDAK`) |
| **7-Segmen** (`W7..W4`) | Dinamis | Sisa waktu giliran (`MM:SS`), koordinat kursor saat `WAKTU OFF`/`KURSOR`, dan hasil akhir (`UIn`, `LoSE`, `drAU`, `P1`, `P2`) |
| **16 LED** (`U16..L1`) | Dinamis | Giliran (`LED0/1`), `sel_valid` (`LED6`), jeda (`LED7`), popup konfirmasi (`LED10`), promosi (`LED12`), CPU berpikir (`LED13`), replay (`LED14`), animasi (`LED15`) |

---

## Build & Simulasi

### 1. Build di Vivado 2026.1

1. Buat proyek RTL kosong di **Vivado 2026.1** dengan part `xc7a35tcpg236-1`.
2. Di **Tcl Console**, masuk ke folder root repositori lalu jalankan:
   ```tcl
   source scripts/setup_vivado.tcl
   ```
   Skrip ini menambahkan `21` file `rtl/*.vhd`, `5` file `sim/*.vhd`, dan `constraints/basys3_chess_mouse.xdc`, menyetel `file_type {VHDL 2008}`, menetapkan `top` sebagai top module, serta meletakkan `rtl/chess_pkg.vhd` di urutan pertama.
3. Jalankan **Run Synthesis**, **Run Implementation**, lalu **Generate Bitstream**.
4. Sambungkan Basys 3, monitor VGA `800×600`, dan mouse USB HID/PS2; buka **Open Hardware Manager → Auto Connect → Program Device** dengan `top.bit`.

### 2. Simulasi Vivado XSim

Jalankan seluruh 4 testbench *self-checking* di PowerShell (kompilasi diarahkan ke `%TEMP%` agar repositori tetap bersih):

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\run_xsim.ps1
```

Atau manual via Vivado CLI:

```powershell
xvhdl --2008 rtl/chess_pkg.vhd rtl/debounce.vhd rtl/clk_vga_mmcm.vhd rtl/vga_timing.vhd rtl/hist.vhd rtl/chess_clock.vhd rtl/bin2bcd.vhd rtl/seg7_driver.vhd rtl/pseudo_legal.vhd rtl/chess_engine.vhd rtl/cpu_player.vhd rtl/replay.vhd rtl/anim.vhd rtl/captured_calc.vhd rtl/ps2_mouse.vhd rtl/menu_ctrl.vhd rtl/game_ctrl.vhd rtl/piece_rom.vhd rtl/vga_render.vhd rtl/top_core.vhd rtl/top.vhd sim/tb_util.vhd sim/tb_captured_calc.vhd sim/tb_ps2_mouse.vhd sim/tb_menu_ctrl.vhd sim/tb_mouse_sys.vhd

xelab work.tb_captured_calc -L unisim -s tb_captured_calc_sim && xsim tb_captured_calc_sim -runall
xelab work.tb_ps2_mouse     -L unisim -s tb_ps2_mouse_sim     && xsim tb_ps2_mouse_sim     -runall
xelab work.tb_menu_ctrl     -L unisim -s tb_menu_ctrl_sim     && xsim tb_menu_ctrl_sim     -runall
xelab work.tb_mouse_sys     -L unisim -s tb_mouse_sys_sim     && xsim tb_mouse_sys_sim     -runall
```

| Testbench XSim | Durasi | Cakupan Verifikasi | Status |
| :--- | :---: | :--- | :---: |
| `tb_captured_calc` | `5.596 ns` | Papan awal (`0`), makan Q+R+P (`+15`), kompensasi promosi ke Ratu ke-2 (`+8`), pemulihan Undo | `PASS` |
| `tb_ps2_mouse` | `736.155 ns` | Handshake 9 perintah IntelliMouse (`0xFF..0xF4`, ID `0x03`), `clamp` `800×600`, klik/scroll, fallback 3-byte (`0x00`), probe `0xF4`, *hot-unplug/replug* | `PASS` |
| `tb_menu_ctrl` | `246 ns` | Reset 4 clock, anti-hover-override, klik baris vs `< / >`, *wrap* 9 opsi, reset preset waktu | `PASS` |
| `tb_mouse_sys` | `962.795 ns` | Dua instans `top_core`: `dut` bermouse (`SW0`, `1.e4 d5 2.exd5`, non-redundansi `SW12/14`, `BTNL`/`BTND`, `[CEK PAPAN]`/`[MAIN LAGI]`, VGA bebas `X/U`) dan `dut_fb` tanpa mouse | `PASS` |

### 3. Verifikasi Inti (GHDL 4.1.0 vs `python-chess`)

- **`tb_engine`:** `200` posisi (`12.800` topeng tujuan legal, `766` eksekusi langkah/undo, skak/mat/pat, `734` kombinasi `cmd_smake`/`cmd_chk`), deteksi `12/12` mutan.
- **`tb_cpu`:** `53` posisi Negamax Alpha-Beta (28 kedalaman 2 tanpa derau, 14 dengan LFSR, 8 kedalaman 3, 3 kedalaman 4) cocok dengan referensi Python.
- **`tb_clock`, `tb_replay`, `tb_sys`, `tb_frames`:** `10` kasus jam BCD, ulang tayang `120` & `450` langkah tanpa selisih, `6` skenario sistem tombol, dan `9` bingkai VGA identik piksel demi piksel terhadap acuan Verilog.

---

## Hasil Implementasi Pasca-Route

Target `xc7a35t-1cpg236c` dengan strategi `Performance_ExplorePostRoutePhysOpt`: seluruh `15.836` net terutekan penuh (`top.bit` = `2.192.206` byte), `0` Error, `0` Critical Warning, `0` DRC.

| Parameter | Hasil Aktual | Catatan |
| :--- | :--- | :--- |
| **Slice LUTs** | `12.332 / 20.800` (`59,29%`) | `12.001` Logic + `331` Memory (`272` Dist. RAM + `59` SRL); turun dari `19.109` (`91,87%`) pasca-optimasi FSM 64 siklus `captured_calc` |
| **Slice Registers (FF)** | `5.533 / 41.600` (`13,30%`) | `5.193` FDRE + `340` FDSE, `0` Latch, `3.722` Slice (`45,67%`), `332` CARRY4 (`4,07%`) |
| **Block RAM (`BRAM`)** | `0,5 / 50` (`1,00%`) | `1 RAMB18E1` pada `u_hist` (`512 × 14` bit) |
| **DSPs (`DSP48E1`)** | `2 / 90` (`2,22%`) | Pipeline 3 tingkat (`AREG/MREG/PREG`) di `u_an` |
| **Clocking & I/O** | `1 MMCME2_ADV`, `3 BUFGCTRL`, `55 IOB` (`51,89%`) | `42` OBUF, `11` IBUF, `2` IOBUF PS/2 (`PULLUP`) |
| **Daya On-Chip** | `0,274 W` (`26,4 °C`) | `0,202 W` dinamis (`73,7%`) + `0,072 W` statis (`26,3%`); margin termal `58,6 °C` (`Confidence: Low` vectorless) |
| **Timing `100 MHz`** | `WNS +0,161 ns`, `WHS +0,053 ns` | **MET** (`12.284` endpoint, `WPWS +3,000 ns`); pulih dari `-38,599 ns` pra-optimasi |
| **Timing VGA `40 MHz`** | `WNS +10,961 ns`, `WHS +0,079 ns` | **MET** (`909` endpoint) |
| **Timing CDC** | `+2,404 ns` (`pix → sys`) & `+0,329 ns` (`sys → pix`) | **MET** dua arah (`0` gagal dari `594` endpoint; `WHS` gabungan `+0,049 ns`) |
| **DRC & Methodology** | `0` DRC, `43` Methodology | `1 SYNTH-6` + `42 TIMING-18` (turun dari `1.043` pra-optimasi) |

| Menu `SW0` (XSim) | Promosi Pion (XSim) | Skakmat (XSim) |
| :---: | :---: | :---: |
| ![Menu SW0 XSim](docs/images/vga_xsim_menu_sw0.png) | ![Popup Promosi XSim](docs/images/vga_xsim_promosi.png) | ![Skakmat XSim](docs/images/vga_xsim_skakmat.png) |

| Vivado Utilization (`59,29%` LUT) | Design Timing Summary (`WNS +0,161 ns`) | Report Power (`0,274 W`) |
| :---: | :---: | :---: |
| ![Vivado Utilization](docs/images/vivado_utilization.png) | ![Vivado Timing Summary](docs/images/vivado_timing_summary.png) | ![Vivado Power & DRC](docs/images/vivado_power_summary.png) |

---

## Tim Pengembang

Proyek akhir mata kuliah **Sistem Digital Lanjut** — Program Studi Teknik Komputer, Fakultas Ilmu Komputer, Universitas Brawijaya (2026). Dosen pengampu: **Nur Hazbiy Shaffan, S.T., M.T.**

| No | Nama Anggota Kelompok 5 | NIM |
| :---: | :--- | :--- |
| 1 | Arva Mada Jayastu | `255150300111053` |
| 2 | Fristian Boas Nathaniel | `255150301111006` |
| 3 | Nabila Safitri | `255150301111008` |
| 4 | Anugerah Bhumi Nalaputra | `255150301111011` |
| 5 | Tertia Najwa Tabitha | `255150301111012` |
| 6 | Farrel Arzaqia Mecca | `255150301111027` |
| 7 | Kamilla Ulfa Berlian Rosyida | `255150307111082` |

- **Fristian Boas Nathaniel (Pemilik Repo):** Integrasi antarmuka Mouse PS/2 (`ps2_mouse`), UI/UX tampilan SVGA `800×600` (menu pengaturan, kontrol adaptif, popup, animasi), integrasi sistem keseluruhan, serta penyusunan laporan akhir lengkap.
- **Rekan Tim Kelompok 5:** Logika dasar aturan catur (`chess_engine`), mesin lawan komputer Negamax Alpha-Beta (`cpu_player`), pengujian, dan dokumentasi kelompok.

---

## Lisensi

Dirilis di bawah [MIT License](LICENSE).
