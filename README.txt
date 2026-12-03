DESA KERAJAAN - Mod Fabric untuk Minecraft Java 1.20.1
=======================================================

ISI MOD
- Petani    : panen tanaman matang lalu tanam ulang (pegang cangkul besi)
- Peternak  : cukur domba dan kawinkan sapi/domba/babi/ayam (jumlah dibatasi)
- Penjaga Desa : armor + pedang besi, menyerang monster
- Penambang : cari bijih yang kelihatan (gua/permukaan) dan tambang (kapak/pickaxe besi)
- Pemburu   : pakai busur, menembak monster dan hewan liar di luar desa
- Raja      : armor emas, tinggal di kastil
- Penjaga Kerajaan : armor + pedang diamond, jaga kastil
Petani/peternak/penambang/pemburu memungut hasil kerjanya dan menyimpannya
ke peti atau barrel dalam radius 12 blok dari tempat mereka muncul.

CARA PAKAI DI GAME (butuh cheat/OP aktif)
  /desa warga   -> memunculkan 11 warga (2 petani, 2 peternak, 3 penjaga, 2 penambang, 2 pemburu)
  /desa kastil  -> membangun kastil 20 blok di depanmu + raja + 8 penjaga kerajaan
Atau ambil Telur Spawn tiap profesi di tab Spawn Eggs (Creative).
TIPS: taruh peti di dekat tempat warga muncul, dan lahan gandum/wortel di sekitar petani.

CARA BUILD (pilih salah satu)
A) Lewat GitHub (paling mudah, tanpa install apa pun)
   1. Buat repo baru di github.com, upload SEMUA isi folder ini (termasuk folder .github)
   2. Buka tab Actions -> tunggu workflow "build" hijau
   3. Klik run tersebut -> Artifacts -> download "desa-kerajaan-jar"
   4. Ambil file desa-kerajaan-1.0.0.jar (BUKAN yang -sources)
B) Lokal: pasang JDK 17 dan Gradle 8.5, lalu di folder ini jalankan:  gradle build
   Hasil: build/libs/desa-kerajaan-1.0.0.jar

PASANG
  Taruh .jar di .minecraft/mods bersama Fabric Loader 1.20.1 dan Fabric API 0.92.2+1.20.1.
