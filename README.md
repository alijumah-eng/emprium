# SISILIA — Jejak Peradaban Islam

Proyek dokumenter sejarah vertikal berdurasi 80 detik. Visual dibuat sebagai **motion graphic sinematik bergaya 2.5D/isometrik** dengan kapal bergerak, pendaratan dan barisan pasukan simbolis, skyline Palermo, serta kanal irigasi. Ini bukan rekonstruksi 3D fotorealistis atau file scene Blender.

## Output

- `output/sicilia-dokumenter-3d.mp4` — dokumenter 80 detik, 720×1280, H.264 + AAC.
- `output/preview-dokumenter.jpg` — cuplikan frame.
- `narration_full.md` — naskah narator bahasa Indonesia.
- `scripts/render_documentary.py` — source renderer, termasuk pembuatan narasi dan musik orkestra sintetis orisinal.
- `index.html`, `src/` — prototipe scene Three.js interaktif.

## Persyaratan

- Python 3.10+
- FFmpeg (harus tersedia di PATH)
- eSpeak dengan voice Bahasa Indonesia (`espeak --voices` harus menampilkan `id`)
- Library Python: Pillow, NumPy

### Instalasi library

Linux / Ubuntu / Debian:

```bash
sudo apt update
sudo apt install -y ffmpeg espeak python3 python3-pip
python3 -m pip install -r requirements.txt --break-system-packages
```

Windows:

1. Instal Python 3.10+.
2. Instal FFmpeg dan tambahkan folder `bin` ke PATH.
3. Instal eSpeak NG dan pastikan tersedia voice Indonesian. Jika perintah `espeak` tidak terdeteksi, sesuaikan executable pada `scripts/render_documentary.py`.
4. Jalankan `py -m pip install -r requirements.txt`.

## Render ulang video

Dari folder repository:

```bash
python scripts/render_documentary.py
```

Hasil akan disimpan ke `output/sicilia-dokumenter-3d.mp4`.

## Prototipe 3D interaktif (Three.js)

```bash
npm install
npm run dev
```

Buka URL lokal yang ditampilkan Vite.

## Catatan editorial

Narasi merangkum peristiwa secara populer. Tanggal dan urutan penaklukan disampaikan secara umum karena kampanye Sisilia berlangsung bertahap selama beberapa dekade. Visual pasukan dibuat simbolis, bukan rekonstruksi taktis.
