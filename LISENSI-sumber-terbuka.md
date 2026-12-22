# Komponen sumber terbuka di MobaCut / Open-source components in MobaCut

MobaCut sendiri bukan sumber terbuka (lihat `LICENSE.txt`), tapi memakai komponen
sumber terbuka di bawah ini. Masing-masing memakai lisensinya sendiri. Teks lisensi
lengkap ada **di dalam aplikasi**, di **Bantuan dan tentang → Lisensi**.

_MobaCut itself is not open source (see `LICENSE.txt`), but it uses the open-source
components below. Each keeps its own license. The full license texts are **inside the
app**, under **Help and about → Licenses**._

| Komponen / Component | Dipakai untuk / Used for | Lisensi / License |
|---|---|---|
| FFmpeg 6.1.1 | Memproses video (program terpisah) / Video processing (separate program) | GNU GPL v3 or later |
| x264 0.164 | Encode H.264 (di dalam FFmpeg) | GNU GPL v2 or later |
| FreeType 2.13.2 | Menggambar teks / Text rendering | FreeType License (FTL) |
| HarfBuzz 8.3.0 | Menata teks / Text shaping | Old MIT |
| zlib 1.3 | Kompresi / Compression | zlib License |
| Python 3.12 | Mesin aplikasi / App engine | PSF License |
| musl | Pustaka C / C library | MIT |
| LLVM libc++ | Pustaka C++ / C++ library | Apache 2.0 with LLVM Exception |
| DejaVu Sans | Huruf watermark / Watermark font | Bitstream Vera / DejaVu |
| Plus Jakarta Sans | Huruf tampilan / UI font | SIL Open Font License 1.1 |
| Lucide | Ikon / Icons | ISC |

## FFmpeg dan x264 (GPL)

FFmpeg dibangun dengan `--enable-gpl --enable-version3`, jadi keseluruhannya di bawah
GNU GPL v3 atau sesudahnya; x264 di bawah GNU GPL v2 atau sesudahnya. FFmpeg dijalankan
MobaCut sebagai **program terpisah** lewat baris perintah.

Sesuai GPL, kode sumber FFmpeg dan x264 yang persis dipakai (beserta skrip membangunnya)
dilampirkan di tiap [rilis](https://github.com/haekall/mobacut/releases) sebagai
**`MobaCut-sumber-ffmpeg-x264.zip`**.

_FFmpeg is built with `--enable-gpl --enable-version3`, so as a whole it is under the GNU
GPL v3 or later; x264 is under the GNU GPL v2 or later. FFmpeg is run by MobaCut as a
**separate program** over the command line. As required by the GPL, the exact FFmpeg and
x264 source code used (with build scripts) is attached to every
[release](https://github.com/haekall/mobacut/releases) as
**`MobaCut-sumber-ffmpeg-x264.zip`**._
