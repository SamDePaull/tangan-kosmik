# Tangan Kosmik

Game 3D di browser yang dimainkan dengan bentuk tangan di depan kamera. Kamu menjadi pendekar penyihir di padang rumput senja: bentuk segel dengan jari, isi tenaganya, lalu dorong tangan untuk meruntuhkan pagoda, menara, dan benteng.

**[Main sekarang](https://samdepaull.github.io/tangan-kosmik/)** (tanpa install, bisa juga tanpa kamera)

![Ledak Fajar menghancurkan pagoda](gambar/sampul.jpg)

| ![Wilayah Hujan Bintang](gambar/wilayah.jpg) | ![Sudut pandang dari belakang bahu](gambar/bahu.jpg) |
|---|---|
| Wilayah Hujan Bintang | Pandangan dari belakang bahu |

## Cara main

1. Klik **Main dengan tangan**, lalu izinkan kamera.
2. Duduk di tempat terang, dengan satu tangan terlihat utuh di kamera.
3. Bentuk satu segel dan tahan sampai lingkaran bidik penuh.
4. **Dorong tangan ke arah kamera** atau **buka telapak dengan cepat** untuk melepas jurus.

| Tombol | Segel | Jurus |
|---|---|---|
| `1` | Telapak terbuka | **Tabir Sunyi**: puing melayang ke depanmu, dorong untuk melempar semuanya |
| `2` | Telunjuk + jari tengah renggang (V) | **Pusaran Jurang**: lubang tarikan yang mencabuti bangunan, lalu meledak |
| `3` | Telunjuk saja | **Ledak Fajar**: cahaya padat yang meledak di sasaran, paling cepat |
| `4` | Ujung jempol bertemu telunjuk | **Tombak Gerhana**: jentikkan, apa pun di garis lurus lenyap |
| `5` | Telunjuk + jari tengah disilangkan | **Wilayah Hujan Bintang**: langit berganti, bintang jatuh mengikuti bidikan |

**Seruan jurus**

Tiap jurus diserukan dalam bahasa Jepang, dan namanya muncul besar di layar. Bagian awal diucapkan selagi tenaga diisi, lalu nama jurusnya diserukan saat kamu melepas.

| Jurus | Seruan | Cara baca |
|---|---|---|
| Tabir Sunyi | 静寂の幕 | Seijaku no Maku |
| Pusaran Jurang | 術式順転「蒼」 | Jutsushiki Junten: Ao |
| Ledak Fajar | 術式反転「赫」 | Jutsushiki Hanten: Aka |
| Tombak Gerhana | 虚式「茈」, didahului rapalan 九綱、偏光、烏と声明、表裏の間 | Kyoshiki: Murasaki |
| Wilayah Hujan Bintang | 領域展開「無量空処」 | Ryōiki Tenkai: Muryōkūsho |

Seruannya bisa dimatikan di Pengaturan, bagian **Suara nama jurus**.

Dengan dua tangan, bentuk Pusaran Jurang di satu tangan dan Ledak Fajar di tangan lain, lalu dekatkan. Hasilnya Tombak Gerhana yang lebih besar.

**Tanpa kamera:** arahkan dengan tetikus, tahan `1` sampai `5`, lalu lepas untuk menembak.

| Tombol | Fungsi |
|---|---|
| `V` | Ganti sudut pandang: dari mata atau dari belakang bahu |
| `M` | Suara nyala atau mati |
| `F` | Layar penuh |
| `R` | Ulang babak, atau ganti tata letak di mode bebas |
| `Esc` | Jeda |

Ada dua mode: **Tantangan** (latihan dan 8 babak dengan waktu dan bintang) dan **Bebas** (bangunan tumbuh lagi setelah hancur).

## Jalankan di laptop sendiri

Butuh Python 3.7 ke atas dan internet. Pustaka 3D dan pelacak tangan diunduh dari CDN saat game dibuka.

```bash
git clone https://github.com/SamDePaull/tangan-kosmik.git
cd tangan-kosmik
python3 jalan.py      # Windows: py jalan.py
```

Browser terbuka sendiri di `http://localhost:8770/`. Membuka `index.html` langsung dengan klik dua kali tidak bisa, karena browser memblokir modul dan kamera untuk berkas lokal.

## Kalau kamera tidak muncul

- Klik ikon di sebelah kiri alamat situs, lalu pastikan kamera diizinkan.
- Di Mac, buka System Settings → Privacy & Security → Camera, dan nyalakan browsermu.
- Tutup aplikasi lain yang sedang memakai kamera, seperti Zoom atau OBS.
- Mulai ulang browser, terutama kalau browser baru saja diperbarui. Di Chrome, buka `chrome://restart`.

Kalau game terasa berat, pilih grafis **Sedang** atau **Hemat** di Pengaturan.

Gambar kamera diproses di perangkatmu sendiri dan tidak dikirim ke mana pun.

## Isi folder

```
index.html          halaman game
style.css           tampilan khusus game ini
js/                 aturan game ini: jurus, babak, dan teks
jurus/              mesin bersama: dunia 3D, fisika bangunan, efek, suara, pelacak tangan
suara/              rekaman efek dan seruan jurus game ini
model/              model pelacak tangan
jalan.py            server kecil untuk main di laptop
```

Folder `jurus/` sama persis dengan yang ada di [Enam Segel](https://github.com/SamDePaull/enam-segel). Kalau mengubah mesinnya, salin juga ke sana.

## Dibuat dengan

- [three.js](https://threejs.org) untuk grafis 3D (MIT)
- [Rapier](https://rapier.rs) untuk fisika bangunan (Apache 2.0)
- [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) dari Google untuk melacak tangan, termasuk berkas di `model/` (Apache 2.0)
- [ElevenLabs](https://elevenlabs.io) untuk seruan berbahasa Jepang dan rekaman efek di `suara/` dan `jurus/suara/` (suara buatan AI)

Musiknya dibuat langsung di browser, dan rekaman efek ditumpuk dengan suara buatan supaya ledakannya bertenaga.

Seruan selain Tabir Sunyi berasal dari *Jujutsu Kaisen* karya Gege Akutami. Ini game buatan penggemar, tidak resmi dan tidak terkait dengan pemegang haknya.
