# Tangan Kosmik

Game 3D di browser yang dimainkan dengan bentuk tangan di depan kamera. Kamu menjadi pendekar penyihir di padang rumput senja: bentuk segel dengan jari, isi tenaganya, lalu dorong tangan untuk meruntuhkan pagoda, menara, dan benteng.

**[Main sekarang](https://samdepaull.github.io/tangan-kosmik/)** (tanpa install, bisa juga tanpa kamera)

![Hollow Purple melesat ke pagoda](gambar/sampul.jpg)

| ![Unlimited Void](gambar/wilayah.jpg) | ![Falling Blossom Emotion dari belakang bahu](gambar/bahu.jpg) |
|---|---|
| Unlimited Void | Falling Blossom Emotion, dari belakang bahu |

## Cara main

1. Klik **Main dengan tangan**, lalu izinkan kamera.
2. Duduk di tempat terang, dengan tanganmu terlihat utuh di kamera.
3. Bentuk satu segel dan tahan sampai lingkaran bidik penuh.
4. Setelah lingkarannya terisi setengah, **dorong tangan ke arah kamera** atau **buka telapak** untuk melepas jurus. Selama tangan bergeser, jurus tidak akan lepas.

| Tombol | Segel | Jurus |
|---|---|---|
| `1` | Satu telapak terbuka, ditahan diam satu detik | **Infinity (Mugen)**: puing berhenti dan melayang di depanmu, dorong untuk melempar semuanya |
| `2` | Kepalan tangan, buka untuk melepas | **Blue (Ao)**: pusaran biru yang menarik semuanya ke satu titik, lalu meledak |
| `3` | Telunjuk saja | **Red (Aka)**: cahaya merah yang menolak dan meledak di sasaran, paling cepat |
| `4` | Ujung jempol bertemu telunjuk | **Hollow Purple (Murasaki)**: jentikkan, apa pun di garis lurus lenyap |
| `5` | Telunjuk + jari tengah disilangkan | **Unlimited Void (Muryōkūsho)**: langit menjadi ruang tanpa batas, bintang jatuh mengikuti bidikan |
| `6` | Kedua telapak terbuka, sama tinggi | **Falling Blossom Emotion**: kubah emas menangkis puing, lalu kelopaknya mencari bangunan terdekat |

**Seruan jurus**

Tiap jurus diserukan dalam bahasa Jepang, dan namanya muncul besar di layar. Bagian awal diucapkan selagi tenaga diisi, lalu nama jurusnya diserukan saat kamu melepas.

| Jurus | Seruan | Cara baca |
|---|---|---|
| Infinity | 無下限呪術「無限」 | Mukagen Jujutsu: Mugen |
| Blue | 術式順転「蒼」 | Jutsushiki Junten: Ao |
| Red | 術式反転「赫」 | Jutsushiki Hanten: Aka |
| Hollow Purple | 虚式「茈」, didahului rapalan 九綱、偏光、烏と声明、表裏の間 | Kyoshiki: Murasaki |
| Unlimited Void | 領域展開「無量空処」 | Ryōiki Tenkai: Muryōkūsho |
| Falling Blossom Emotion | 秘伝「落花の情」 | Hiden: Rakka no Jō |

Seruannya bisa dimatikan di Pengaturan, bagian **Suara nama jurus**.

Dengan dua tangan, bentuk Blue di satu tangan dan Red di tangan lain, lalu dekatkan. Hasilnya Hollow Purple yang lebih besar.

**Menoleh:** telapak terbuka untuk menoleh, bentuk segel untuk jurus. Buka telapak, berhenti sebentar sampai muncul dua panah, lalu geser ke kiri atau kanan. Tarik kembali untuk berhenti. Selama tangan membentuk segel, pandangan tidak berputar. Kalau tidak ada lagi bangunan di layar, pandangan mencari sendiri. Dengan tetikus, dekatkan penunjuk ke tepi layar.

**Tanpa kamera:** arahkan dengan tetikus, tahan `1` sampai `6`, lalu lepas untuk menembak.

| Tombol | Fungsi |
|---|---|
| `A` `D` atau panah kiri kanan | Menoleh (bisa juga menyeret dengan tombol kanan tetikus) |
| `X` | Batalkan jurus yang sedang diisi |
| `V` | Ganti sudut pandang: dari mata atau dari belakang bahu |
| `M` | Suara nyala atau mati |
| `F` | Layar penuh |
| `R` | Ulang babak, atau ganti tata letak di mode bebas |
| `Esc` | Jeda |

Ada dua mode: **Tantangan** (latihan dan 9 babak dengan waktu dan bintang) dan **Bebas** (bangunan tumbuh lagi setelah hancur). Babak **Nusantara** terbuka sejak awal: sasarannya Gedung DPR/MPR, dapur SPPG Badan Gizi Nasional, dan Koperasi Merah Putih. Ketiganya juga muncul di tata letak pertama mode Bebas.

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
js/                 aturan game ini: jurus, babak, gedung khusus, teks, dan logo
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

Nama jurus, seruan, dan segelnya mengikuti Gojo Satoru dari *Jujutsu Kaisen* karya Gege Akutami. Ini game buatan penggemar, tidak resmi dan tidak terkait dengan pemegang haknya.

Nama Gedung DPR/MPR, Badan Gizi Nasional, dan Koperasi Merah Putih hanya dipakai sebagai latar cerita khayalan. Game ini tidak terkait dengan lembaga mana pun, dan modelnya dibuat tanpa lambang atau logo resmi.
