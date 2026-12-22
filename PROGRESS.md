# Progress Dunia Bengkel Budget Napas

## 2026-12-20
- Layout dikunci: kota kotak, barrier natural tidak visible.
- Barat anak chopper/choppy/British: **Kampung Ujung** — kolong jembatan skate park graffiti (foto dari Roy, termasuk Republik Kandang Babi dan Chopper Toskol), bar berantakan bisa dimasukin, Lady Chopper, gigs Paguyuban Terbelakang, Jamu Sido Nongol.
- Timur bobber/scrambler/cafe racer: **ABCD** — perkotaan kiblat SCBD, club malam bisa dimasukin.
- Utara: lapangan tanah flat tracker + pantai dan laut.
- Selatan: perumahan spawn, modal sepeda, kerja, beli rongsok, build di Bengkel Bang Udin.
- Semua sistem tambahan masuk bertahap: razia STNK, bensin eceran, tambal ban, pasar loak, siang malam cuaca, foto spot, papan pengumuman, mini game per daerah, reputasi kampung, garasi pribadi.
- Bible dunia ditulis dan repo ini dibuat sebagai rumah progress.

## Menunggu
- Foto graffiti dari Roy untuk kolong jembatan Kampung Ujung.
- Tahap 1 fondasi: kota kotak, bengkel tengah, empat daerah, jalan keliling, barrier natural.

## Tahap 1 — Greybox 3D selesai (2026-12-20)
- Scene blockout Three.js di `greybox/index.html`: kota kotak, utara laut/pantai/lapangan tanah oval flat tracker 27, barat Kampung Ujung (jembatan kolong skate park, panggung gigs Paguyuban Terbelakang, bar + Lady Chopper, Jamu Sido Nongol, rumah Kunyuk), timur ABCD (gedung kaca, club malam, kafe Indra), selatan perumahan spawn + loakan Pak Hendra, tengah Bengkel Budget Napas + warung Madura tangki biru + papan pengumuman, jalan keliling touring, barrier natural empat sisi (laut; sungai + rel + jembatan macet; gedung rapat; sawah + bukit becek), tanpa dinding kaca visible.
- Cara membuka: buka `greybox/index.html` di Chrome (butuh internet untuk Three.js CDN). Drag untuk orbit, scroll zoom, WASD/panah geser kamera.
- Ini blockout fondasi, belum ada gameplay: belum ada karakter, kendaraan, interior, atau sistem ekonomi.
- Berikutnya: tahap 2 inti hidup (sepeda modal awal, kerja, duit, beli rongsok, build di Bang Udin) di atas fondasi ini, dan foto graffiti Roy untuk kolong jembatan.

## Rombak v2 — Greybox organik lebih gede (2026-12-20)
- Vonis Roy atas v1: wilayah kurang gede, jangan cuma berjejer; dibikin abstrak tapi masih masuk akal dan rapih. ABCD diminta punya beberapa jalan yang menelusuri gedung-gedung buat nikmatin city light malam hari, rute jalannya jangan kayak grid perkotaan pada umumnya.
- Wilayah diperbesar sekitar 3x v1 (dari blok 240x240 jadi bentang kurang lebih 750x720). Batas daerah tidak lagi kotak berjejer: tanah tiap daerah berbentuk blob melengkung/berlekuk, jalan utama dan gang mengikuti kurva, bangunan tersebar organik menghadap jalan.
- ABCD: empat rute jalan melengkung menelusuri sela gedung kaca (bukan grid), plus jalan layang melengkung naik-turun melintasi ABCD dengan tiang penyangga. Gedung kaca bervariasi tinggi dengan jendela prosedural. Mode malam city light: tombol "Mode malam ABCD" atau tombol N — jendela gedung, lampu jalan, dan neon club menyala.
- Kampung Ujung: jalan kampung berlekuk ke kolong jembatan diagonal, gang tanah bercabang, rumah menghadap jalan. Utara: garis pantai melengkung, oval flat tracker lebih besar. Spawn: jalan komplek melingkar tidak kaku, rumah mengelilingi loop. Jalan touring keliling mengikuti bentuk kota.
- Cara membuka sama: `greybox/index.html` di Chrome (internet untuk Three.js CDN), drag orbit, scroll zoom, WASD/panah geser kamera, N atau tombol kanan atas untuk siang/malam.
- Tetap blockout fondasi, belum gameplay: belum ada karakter, kendaraan, interior, graffiti asli (menunggu foto Roy), atau sistem ekonomi.

## Adaptasi HP / mobile (2026-12-21)
- Greybox v2 dibuat enak dibuka di HP Android: viewport mobile, canvas full-screen portrait/landscape, 1 jari orbit, cubit zoom, 2 jari geser, tombol sentuh besar Mode malam ABCD + Reset kamera, joystick virtual kiri bawah buat gerak (pengganti WASD), kamera awal portrait lebih jauh biar dunia masuk frame.
- Ringan di HP: devicePixelRatio dicap 1.75 di mobile (2 di desktop), shadow map 1024 di mobile. Desktop orbit/scroll/WASD/tombol N tetap jalan.
- Terverifikasi screenshot viewport HP portrait 412x915 dan landscape 915x412: dunia terbaca, tombol tidak menutupi layar berlebihan, tidak blank.
- Cara buka di HP: buka file `greybox/index.html` di Chrome HP (butuh internet untuk Three.js CDN). Landscape paling enak buat lihat dunia utuh.

## Gigs pindah ke kolong jembatan Kampung Ujung (2026-12-21 malam)
- Arahan Roy: "gigsnya di bikin di kolong jembatan kampung Chopper aja nyuk, bikin lebih menarik dong lay outnyaa". Panggung Paguyuban Terbelakang dipindah dari lekukan jalan kampung ke dalam kolong jembatan, layout kolong dibangun ulang jadi venue yang menyatu dengan skate park (skate park tidak dihapus).
- Layout baru di `greybox/index.html`: panggung utama di bawah dek sisi barat menghadap timur, pilar jadi bingkai backdrop, dinding graffiti belakang panggung (placeholder crop logo Chopper Toskol dari Roy + bidang warna abstrak, logo asli utuh menyusul), banner "PAGUYUBAN TERBELAKANG", truss lampu panggung hangat + kerucut cahaya, penonton berundak melengkung tiga tingkat dengan celah gang masuk tenggara, quarter pipe skate jadi dinding samping venue, mini ramp/ledge/rail di belakang undakan, festoon/string lights antar pilar, parkir chopper setengah lingkaran menghadap panggung, lapak jualan selatan + lapak merch utara, gerbang "GIGS KOLONG" dan jalur masuk dari jalan kampung. Distrik lain tidak diubah; kontrol HP (orbit sentuh, pinch, joystick, tombol malam/reset, cap DPR) tetap.
- Mode malam: lampu panggung, festoon, dan cahaya hangat venue ikut menyala terang bersama mode malam ABCD; siang lampu gigs tetap hangat terbaca.
- Terverifikasi screenshot HP portrait 412x915 fokus kolong (siang + malam) dan landscape dunia utuh dari salinan lokal Three.js: panggung terbaca di kolong, HUD tidak menutupi, tidak blank. Belum teruji di HP fisik; buka HTML tetap butuh internet untuk CDN Three.js.
- Bible (README) dan `daerah/kampung-ujung.md` diperbarui mengikuti keputusan ini.
