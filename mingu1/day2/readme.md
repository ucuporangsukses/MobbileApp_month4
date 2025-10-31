Evaluasi Hari ke-2 Bulan ke-4
1. Jelaskan konsep dasar React Native sebagai framework cross-platform, termasuk perbedaan utamanya dengan React untuk web. Sertakan penjelasan singkat tentang peran New Architecture di React Native v0.80 dan bagaimana hal itu memengaruhi performa aplikasi mobile.
Jawab: React Native adalah framework cross-platform untuk membuat aplikasi Android dan iOS menggunakan JavaScript dan React. Berbeda dari React web yang merender HTML di browser, React Native merender komponen native seperti View dan Text. Versi v0.80 membawa New Architecture (JSI, Fabric, TurboModules) yang membuat komunikasi JavaScript–native lebih cepat dan efisien, sehingga performa aplikasi meningkat.

2. Bandingkan React Native CLI dan Expo dari segi arsitektur serta proses build. Diskusikan satu kelebihan dan satu kekurangan masing-masing, lalu berikan contoh skenario proyek di mana Anda akan memilih salah satu di atas, beserta alasannya.
Jawab: React Native CLI memberi akses ke folder android/ dan ios/ dengan build melalui Android Studio atau Xcode, sedangkan Expo memakai SDK sendiri dan build lewat Expo CLI. CLI unggul karena fleksibel menambah modul native, tapi setup-nya rumit. Expo mudah digunakan, tapi terbatas pada fitur native. Expo cocok untuk proyek ringan, sementara CLI lebih pas untuk aplikasi kompleks seperti kamera atau sensor.

3. Dalam setup environment Android menggunakan command-line tools, jelaskan mengapa SDK Platforms (android-35), Build Tools (35.0.0), dan Platform Tools masing-masing diperlukan untuk React Native. Berikan contoh bagaimana ketidakhadiran salah satu komponen tersebut dapat menyebabkan masalah saat menjalankan proyek pertama Anda di VS Code.
Jawab:

SDK Platforms (android-35): Menyediakan API Android target build.

Build Tools (35.0.0): Mengompilasi dan mengemas APK.

Platform Tools: Menjalankan dan debugging aplikasi dengan adb. Jika Build Tools tidak ada, build akan gagal dengan pesan “failed to find Build Tools version 35.0.0” di VS Code.

4. Bahas prasyarat umum setup React Native CLI v0.80, seperti Node.js, Watchman, dan Yarn, termasuk alasan mengapa masing-masing diperlukan untuk menjembatani JavaScript ke native runtime.
Jawab: Node.js menjalankan runtime JavaScript, Watchman memantau perubahan file untuk hot reload, dan Yarn mengelola dependency proyek. Ketiganya dibutuhkan agar kode JavaScript bisa dijalankan dan terhubung dengan komponen native secara efisien.

5. Deskripsikan struktur folder utama dalam proyek React Native CLI, termasuk fungsi folder android/, ios/, dan file-file JS seperti App.js serta metro.config.js. Jelaskan bagaimana struktur ini mendukung pengembangan cross-platform dan navigasi di VS Code.
Jawab: Struktur utama proyek terdiri dari:

android/ dan ios/ untuk kode native,

App.js sebagai komponen utama,

index.js sebagai entry point, dan

metro.config.js untuk konfigurasi bundler. Struktur ini memisahkan kode native dan JavaScript, memudahkan navigasi di VS Code, serta mendukung pengembangan lintas platform.
