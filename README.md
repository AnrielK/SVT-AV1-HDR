# SVT-AV1-HDR + Tritium – Windows buildy

Automatické Windows buildy z aktuálního kódu:

- [juliobbv-p/svt-av1-hdr](https://github.com/juliobbv-p/svt-av1-hdr)
- [Uranite/svt-av1-tritium](https://github.com/Uranite/svt-av1-tritium)

Workflow `.github/workflows/build.yml` stáhne zdrojáky přímo z upstreamu (bez forku),
přeloží SVT-AV1 a ffmpeg (libsvtav1 + libopus + libvmaf) přes MSYS2 a výsledek nahraje do Releases.

Každý zip obsahuje `ffmpeg-<varianta>.exe`, `ffprobe.exe`, `SvtAv1EncApp-<varianta>.exe`,
potřebné DLL a `versions.txt` s commity.

Spouští se ručně (Actions → Run workflow, volba `force`) a automaticky každé pondělí;
nový release vznikne jen při změně v upstreamu.
