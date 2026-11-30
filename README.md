# Grafika Calc

Kalkulator interaktif berbasis web untuk rumus-rumus mata kuliah Grafika Komputer
(Mod 9 Pencahayaan, Mod 12 NeRF; Mod 10, 11, 13 menyusul). Semua hitungan berjalan di
browser, tanpa backend. Setiap hasil ditampilkan bersama langkah-langkahnya seperti di slide.

## Mulai

```bash
npm install
npm run dev      # buka alamat yang tampil di terminal
npm test         # unit test dari angka-angka slide
npm run build    # cek tipe + build produksi (dipakai CI)
```

Butuh Node.js 18 atau lebih baru.

## Struktur

```
src/
├─ core/            # fungsi murni, TANPA UI, wajib ada test
│  ├─ types.ts      # kontrak Step / CalcResult (jangan diubah sepihak)
│  ├─ lighting.ts   # #2  Lambert, Phong/Blinn-Phong
│  ├─ pbr.ts        # #3  GGX, Schlick, Smith, Cook-Torrance
│  ├─ mesh.ts       # #4  face bola UV, Euler
│  ├─ mlp.ts        # #4  MLP mini, positional encoding
│  ├─ nerf.ts       # #5  volume rendering, sampling
│  ├─ loss.ts       # #6  MSE/sum, demo training
│  └─ __tests__/    # #7  test dari angka slide
├─ components/      # StepViewer, FormulaView, NumField (bersama)
└─ pages/           # satu halaman per topik; daftar tab di pages/index.tsx
```

## Pembagian tugas

| # | Peran | Berkas utama | Selesai kalau |
|---|---|---|---|
| 1 | Tech lead / integrator | `App.tsx`, `components/`, `.github/`, `pages/index.tsx` | Deploy jalan, CI hijau, semua PR ter-review, halaman beranda |
| 2 | Lambert + Phong/Blinn-Phong | `core/lighting.ts`, `pages/LambertPage.tsx` | Tab lengkap: Lambert, Phong vs Blinn-Phong, kurva intensitas, jawaban Latihan 2 |
| 3 | PBR + viewer 3D | `core/pbr.ts`, `components/SphereViewer.tsx`, `pages/PbrPage.tsx` | D/F/G tampil terpisah, slider metallic/roughness, bola 3D (Three.js) dipakai #2 juga |
| 4 | Mesh + MLP + Positional Encoding | `core/mesh.ts`, `core/mlp.ts`, 2 halaman | Face quad/segitiga + cek Euler; MLP contoh = 0.85; PE panjang 2L |
| 5 | Volume rendering NeRF | `core/nerf.ts`, `pages/VolumeRenderPage.tsx` | Stratified + hierarchical sampling, visualisasi sinar |
| 6 | Loss + demo training | `core/loss.ts`, `pages/LossPage.tsx` | Mode sum/mean, coarse+fine, animasi gradient descent |
| 7 | QA, test, dokumentasi | `core/__tests__/`, `docs/`, laporan | Semua angka slide ada di test, validasi input, mode latihan soal, laporan/presentasi |

Dependensi: #1 menyelesaikan kerangka lebih dulu (sudah ada versi awal di repo ini).
#2 memakai `<SphereViewer>` dari #3, jadi sepakati props-nya di awal
(misalnya `lightDir`, `normal`, `params`) dan pakai placeholder sampai siap.

## Aturan main

1. **Fungsi di `core/` selalu mengembalikan `CalcResult<T>`** = nilai + `Step[]`.
2. **Tulis test dulu** dari angka slide; PR tanpa test ditolak.
3. **Validasi input** di `core/` (throw `Error` berpesan jelas); UI menangkapnya dan menampilkan pesan.
4. Pisahkan **nilai mentah** dan **nilai tampilan**: pembulatan hanya lewat `fmt()`.
5. Satu orang, satu folder/berkas utama. Tab baru = tambah satu baris di `pages/index.tsx`.
6. Library baru (Three.js, Recharts, dll) ditambahkan oleh pemilik fiturnya, lewat PR kecil yang hanya mengubah `package.json`.

## Git workflow

- `main` selalu hijau (test + build lulus). Jangan push langsung ke `main`.
- Branch: `feat/<topik>` (misal `feat/pbr`), `fix/<topik>`.
- PR kecil, minimal 1 reviewer. Merge setelah CI hijau.
- Commit pakai kalimat jelas, misal `feat(nerf): tambah stratified sampling`.

## Catatan salah ketik di slide

Lihat `docs/CATATAN-SLIDE.md` supaya tidak ikut ter-copy ke kode atau laporan.
