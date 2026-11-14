# Glosarium istilah proyek

Diperbarui: 2026-11-14. Glosarium tim dalam bahasa Indonesia untuk istilah yang dipakai dokumen dan kontrak repo ini. Nama field ditulis persis seperti di file agar mudah dicari. Semua contoh angka di sini hanya ilustrasi, bukan hasil analisis lunar.

Rujukan utama: [pernyataan challenge](challenge/statement.md) beserta [PDF sumbernya](sources/challenge-statement-2026.pdf), [definisi metrik](science/metrics.md), [metode geometri](science/method.md) dan [kontrak data](architecture/contracts.md). Bila glosarium ini berbeda dengan metrics.md atau schema, yang berlaku adalah metrics.md dan schema.

## Proyek dan challenge

| Istilah | Arti sederhana | Konteks di proyek |
| --- | --- | --- |
| Lunar Landing Site Navigation | Nama proyek ini. | Jawaban tim untuk challenge Lunar Landing Site Navigator. |
| Lunar Landing Site Navigator | Judul challenge NASA Space Apps 2026. | Sumber requirement; lihat statement.md. |
| Requirement (R) | Kebutuhan inti yang diminta pernyataan challenge. | R1–R5 di statement.md. |
| Objective (O) | Hal yang "boleh dipertimbangkan" tetapi disebut eksplisit. | O1–O8. |
| Consideration (C) | Pertimbangan teknis dan pengalaman pengguna. | C1–C12. |
| Baseline | Kemampuan dasar yang harus jalan lebih dulu. | Sinar Matahari langsung dan visibilitas Bumi langsung untuk situs pilihan. |
| Extension | Fitur tambahan setelah baseline. | Relay, mast, rover; bukan bagian baseline. |
| Mission planner | Orang yang merencanakan pelaksanaan misi. | Pengguna utama produk. |
| CLPS | Commercial Lunar Payload Services, program NASA untuk pengiriman muatan ke Bulan oleh penyedia komersial. | Konteks misi di PDF. Juga awalan identifier kontrak (`clps-`), bukan nama proyek. |
| Landing site | Lokasi pendaratan. | Nama kawasan belum menentukan satu titik pengamat; kontrak butuh koordinat. |
| Curated list | Daftar situs yang dipilih dan diperiksa tim, lengkap dengan koordinat dan sumber. | O1. Belum ada di repo. |
| Custom coordinates | Koordinat yang dimasukkan pengguna sendiri. | O1. |
| Scenario | Satu kombinasi pilihan dan asumsi yang dievaluasi. | Situs A pada periode X dengan aturan Y. |
| Slip | Pergeseran jadwal atau lokasi misi. | B1, C12: perlu evaluasi ulang yang cepat. |
| Power generation potential | Peluang menghasilkan daya dari sinar Matahari. | Bukan watt yang benar-benar dihasilkan. |
| Direct-to-Earth (DTE) | Komunikasi langsung ke Bumi tanpa satelit relay. | Perlu Bumi terlihat di atas horizon. |
| Geometric opportunity | Peluang menurut geometri di bawah asumsi yang dinyatakan. | Cara proyek menyebut hasilnya; lihat kebijakan klaim. |

## Bulan, permukaan, dan astronomi

| Istilah | Arti sederhana | Catatan |
| --- | --- | --- |
| South pole | Kutub selatan Bulan. | Geometrinya membuat cahaya dan visibilitas Bumi sangat bervariasi. |
| Topography / terrain | Bentuk dan ketinggian permukaan. | Bukit, lereng, kawah. |
| Horizon | Batas pandangan ke langit dari titik pengamat. | Di Bulan ditentukan medan dan kelengkungan, tanpa atmosfer. |
| Skyline | Profil sudut elevasi medan tertinggi di sekeliling pengamat, per arah azimut. | `skyline[az]`; tidak bergantung waktu. |
| Azimuth | Sudut arah mengelilingi pengamat. | Dari utara lokal searah jarum jam, [0, 360). Di kutub dipakai definisi khusus (method.md §2). |
| Elevation angle | Sudut di atas bidang horizontal lokal. | Bukan tinggi dalam meter, dan bukan "di atas skyline". |
| Clearance | Elevasi pusat benda dikurangi elevasi skyline pada azimut benda itu. | Positif berarti pusat benda di atas medan. |
| Margin | Batas clearance minimum agar Bumi dihitung terlihat. | `earth_elevation_margin_deg`, 0–90° di kontrak. |
| Solar elevation | Sudut elevasi Matahari. | Ditampilkan menonjol (C4); bukan daya panel. |
| Sunset / sunrise | Peralihan Matahari dari terlihat ke tidak terlihat / sebaliknya, menurut aturan yang dipakai. | Definisi persis di metrics.md. |
| Earthset / earthrise | Peralihan yang sama untuk Bumi. | Memakai `direct_earth_visible`. |
| Lunar day | Satu siklus Matahari di suatu lokasi di Bulan, sekitar 29,5 hari Bumi. | Jangan diartikan 24 jam. |
| Libration | Goyangan semu Bulan dilihat dari Bumi. | Arah Bumi dari permukaan Bulan juga ikut berubah (C10). |
| Parallax | Beda arah karena posisi pengamat berbeda. | Dari permukaan Bulan ke Bumi sekitar 0,26°; karena itu vektor harus topocentric. |
| Topocentric | Dihitung dari titik pengamat di permukaan, bukan dari pusat benda. | Sun/Earth az–el di method.md. |
| Atmospheric refraction | Pembelokan cahaya oleh atmosfer. | Tidak ada di Bulan (C3). |

## Data dan perhitungan

| Istilah | Arti sederhana | Catatan |
| --- | --- | --- |
| LRO | Lunar Reconnaissance Orbiter, pengorbit Bulan NASA. | Membawa LOLA. |
| LOLA | Lunar Orbiter Laser Altimeter, instrumen laser untuk topografi Bulan. | Sumber terrain yang disebut PDF (C2). |
| PGDA | Planetary Geodesy Data Archive di NASA Goddard. | Menyediakan produk DEM LOLA dan peta iluminasi. |
| DEM | Digital Elevation Model, grid ketinggian permukaan. | Bukan foto. |
| GeoTIFF | Format raster TIFF dengan informasi geografis. | Berkas besar, tidak di-commit ke Git. |
| Resolution | Ukuran sel grid. | Sel kecil belum tentu berarti error kecil. |
| Ephemeris | Posisi dan gerak benda langit sebagai fungsi waktu. | Dari SPICE; dicek silang dengan JPL Horizons (C1). |
| SPICE / NAIF | Sistem data dan perangkat lunak geometri dari Navigation and Ancillary Information Facility, NASA JPL. | Kernel: posisi, orientasi, frame, konstanta, waktu. |
| SPICE kernel | Berkas data masukan SPICE. | Contoh `de440s.bsp`, `naif0012.tls`. |
| JPL Horizons | Layanan ephemeris dari NASA JPL. | Pembanding independen. |
| Body-fixed frame | Sistem koordinat yang ikut berputar dengan benda. | Harus disebut eksplisit di kontrak. |
| ME / PA frame | Mean Earth/Polar Axis dan Principal Axis, dua frame body-fixed Bulan. | Proyek memakai ME; jangan dicampur dengan PA. |
| Observer height | Tinggi titik pengamat di atas permukaan DEM. | Default 2 m. |
| Sampling / step | Menghitung nilai pada waktu-waktu berjarak tetap. | `step_seconds`. |
| Bisection | Mempersempit waktu peralihan dengan membagi dua selang berulang kali. | Event diperhalus sampai ≤60 s. |
| Interpolation | Memperkirakan nilai di antara titik data. | Bilinear pada DEM, linear pada skyline. |
| Convergence check | Memeriksa apakah hasil stabil ketika langkah diperhalus. | Stabil belum berarti benar. |
| Validation | Membandingkan hasil dengan acuan independen yang definisinya cocok. | Berbeda dari mengecek JSON valid. |
| Provenance | Jejak asal hasil: dataset, versi atau hash, metode, parameter. | Wajib pada hasil `computed`. |
| Uncertainty | Rentang ketidakpastian hasil. | Banyak digit belum berarti akurat. |

## Kontrak dan JSON Schema

| Istilah | Arti sederhana | Catatan |
| --- | --- | --- |
| Contract | Kesepakatan nama field, tipe, satuan, dan makna data. | `contracts/`, status proposed v1. |
| JSON Schema (draft 2020-12) | Bahasa aturan untuk bentuk data JSON. | Schema saja tidak menjalankan validasi. |
| Validator | Program yang memeriksa data terhadap schema. | Mis. Python `jsonschema`. |
| `schema_version` | Versi kesepakatan bentuk data. | `clps-analysis-v1`, `clps-result-v1`. |
| Fixture | Data contoh sintetis untuk pengembangan. | Bukan hasil perhitungan; `data_state: "fixture"`. |
| Placeholder | Nilai pengganti sementara. | `TEAM_MUST_SPECIFY_FRAME` bukan nama frame. |
| `required` | Field yang wajib ada. | Tidak memeriksa kebenaran sains. |
| `enum` / `const` | Salah satu dari daftar nilai / satu nilai yang harus sama persis. | Status event / versi schema. |
| `minimum` / `exclusiveMaximum` | Batas bawah yang termasuk / batas atas yang tidak termasuk. | Longitude kurang dari 360. |
| `additionalProperties: false` | Menolak field di luar definisi. | Berlaku hampir di semua objek kontrak. |
| `pattern` | Pola teks yang harus cocok. | `Z$` mewajibkan akhiran Z, belum memastikan tanggal valid. |
| `format` | Penanda format seperti date-time. | Hanya diperiksa bila validator menyalakan format checking. |
| `if` / `then` / `else` | Aturan bersyarat. | Event `predicted` wajib punya waktu. |
| Null | Nilai tidak tersedia. | Di kontrak ini `null` berarti belum dihitung, bukan 0. |

## Field hasil, metrik, dan event

| Field / istilah | Arti sederhana | Hal yang mudah tertukar |
| --- | --- | --- |
| `data_state` | Asal hasil: `computed`, `fixture`, atau `unavailable`. | `computed` belum otomatis tervalidasi. |
| `samples[]` | Nilai pada tiap waktu sampel. | Bukan ringkasan seluruh periode. |
| `summary` | Ringkasan seluruh interval. | Bukan nilai satu sampel. |
| `sun_visible_disk_fraction` | Bagian luas disk Matahari yang terlihat, 0–1. | 0,5 = separuh disk, bukan 50% daya. |
| `mean_visible_solar_disk_fraction` | Rata-rata fraksi disk terlihat, berbobot durasi. | Separuh disk terlihat terus → 0,5. |
| `sunlit_time_fraction` | Fraksi waktu dengan bagian disk mana pun terlihat. | Contoh yang sama → 1, bukan 0,5. |
| `longest_dark_interval_seconds` | Rentang gelap terpanjang yang bersambung. | Bukan jumlah semua periode gelap; tandai bila terpotong batas interval. |
| `direct_earth_visible` | Bumi terlihat langsung menurut aturan dan margin yang dipilih. | `null` bila belum dihitung. |
| `direct_earth_visible_fraction` | Fraksi waktu Bumi terlihat langsung. | Tidak menjamin link radio. |
| `longest_direct_gap_seconds` | Rentang terpanjang tanpa Bumi terlihat langsung. | Berbeda dari periode gelap. |
| `center` / `any_sliver` / `full_disk` | Aturan visibilitas Bumi: pusat di atas skyline plus margin / bagian mana pun terlihat / seluruh disk terlihat. | Perbandingan hanya sah dengan aturan yang sama. |
| `predicted` | Event ditemukan di dalam interval, lengkap dengan waktu. | Tidak harus memakai ML; geometri juga "memprediksi". |
| `not_within_interval` | Event tidak ditemukan sebelum akhir interval. | Bukan berarti tidak pernah terjadi. |
| `not_computed` | Belum dihitung. | Status fixture saat ini. |
| `unavailable` | Data atau model tidak bisa mendukungnya. | Berbeda dari belum dihitung. |
| `seconds_from_start` | Jarak event dari `start_utc`, dalam detik. | Bukan hitung mundur dari jam sekarang. |
| Countdown | Sisa waktu dari kursor waktu ke event. | Dihitung ulang saat kursor bergeser. |
| UTC / `Z` | Skala waktu kontrak / penanda offset UTC nol. | 00:00Z = 07:00 WIB pada tanggal yang sama. |
| `[start, end)` | Awal termasuk, akhir tidak termasuk. | Event tepat di `end` berada di luar interval. |
| Time-weighted | Tiap nilai diberi bobot sesuai durasi yang diwakilinya. | Langkah terakhir yang lebih pendek berbobot lebih kecil. |
| Truncated | Rentang yang menyentuh awal atau akhir interval. | Panjang sebenarnya bisa lebih lama. |
| Delivered power | Daya yang benar-benar dihasilkan sistem. | Tidak dihitung proyek ini. |
