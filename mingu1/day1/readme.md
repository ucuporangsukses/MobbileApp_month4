1. Tujuan Pembelajaran

Setelah menyelesaikan pembelajaran pada hari ini, peserta diharapkan mampu:

Memahami perbedaan mendasar antara pengembangan aplikasi native, hybrid, dan cross-platform.

Menjelaskan posisi React Native dalam ekosistem pengembangan aplikasi mobile.

Mengidentifikasi tantangan dan keuntungan utama dalam pengembangan aplikasi mobile dibandingkan dengan pengembangan web.

Fokus Utama:
Memberikan pemahaman dasar mengenai konsep, jenis, serta posisi React Native dalam dunia pengembangan aplikasi mobile modern.

Output yang Diharapkan:
Peserta mampu menjelaskan secara lisan maupun tertulis mengenai:

Perbedaan pendekatan native, hybrid, dan cross-platform.

Kelebihan dan kekurangan masing-masing pendekatan.

Peran React Native sebagai solusi efisien dalam pengembangan lintas platform.

2. **Materi Pembelajaran**
**A. Definisi Mobile App Development**

Mobile App Development adalah proses menyeluruh untuk merancang, membangun, menguji, merilis, serta memelihara aplikasi yang berjalan di perangkat mobile seperti smartphone dan tablet.
Proses ini melibatkan pembuatan aplikasi yang ditujukan untuk platform tertentu (seperti Android atau iOS) dan memanfaatkan kemampuan perangkat seperti kamera, GPS, sensor gerak, penyimpanan lokal, notifikasi, hingga proses latar belakang (background process).

Dalam pengembangan aplikasi mobile, developer perlu memperhatikan faktor seperti performa, kenyamanan pengguna, serta kepatuhan terhadap kebijakan distribusi di Play Store dan App Store.

Pendekatan Implementasi

Dalam praktiknya, terdapat beberapa pendekatan yang umum digunakan, yaitu:

.Native Development — menggunakan bahasa pemrograman khusus platform seperti Kotlin (Android) atau Swift (iOS).

. Hybrid Development — membungkus kode web (HTML, CSS, JavaScript) ke dalam aplikasi native menggunakan WebView.

. Cross-Platform Native Development — menggunakan framework seperti React Native atau Flutter, yang memungkinkan pembuatan aplikasi untuk dua platform sekaligus dengan satu basis kode.

. *Fokus Utama:*
Menjelaskan konsep dasar pengembangan aplikasi mobile dan berbagai pendekatan implementasinya (native, hybrid, dan cross-platform).

*Output yang Diharapkan:*
Peserta dapat memahami dan menjelaskan:

.Pengertian serta tujuan dari pengembangan aplikasi mobile.

. Perbedaan antara tiga pendekatan utama dalam pembuatan aplikasi mobile.

. Komponen penting dalam proses pembuatan aplikasi seperti paket rilis, izin (permissions), dan metadata.

B. **Perbedaan Web Development vs Mobile App Development**

Web Development fokus bikin aplikasi atau situs yang dijalankan lewat browser kayak Chrome atau Firefox. Jadi pengguna gak perlu install, cukup buka lewat link aja.

Sementara Mobile App Development fokus bikin aplikasi yang jalan di HP dan harus diinstal lewat Play Store atau App Store.

3. **Uraikan tahapan Discovery & Requirement dalam siklus hidup aplikasi mobile. Bagaimana tahap ini memengaruhi keputusan target platform (Android/iOS) dan kebutuhan offline/online?**
Tahap Discovery & Requirement tuh langkah awal buat nentuin arah dan tujuan pengembangan aplikasi. Di sini tim bakal ngumpulin info soal masalah yang mau diselesaikan, siapa pengguna utamanya, dan fitur apa aja yang dibutuhin.
Biasanya yang dilakukan di tahap ini:

.Nentuin masalah utama dan kebutuhan pengguna.

. Milih target platform (Android/iOS) sesuai pasar pengguna.

. Nentuin fitur penting dan mode kerja aplikasi (offline, online, atau gabungan).

. Analisis risiko kayak koneksi internet, keamanan, dan kemampuan perangkat.

Tahap ini penting banget karena nentuin arah teknis berikutnya. Misalnya, kalau mayoritas pengguna Android, fokus dulu ke Android. Atau kalau aplikasi harus bisa jalan tanpa internet, berarti perlu sistem penyimpanan lokal.

Intinya, Discovery & Requirement jadi dasar buat semua keputusan di tahap pengembangan selanjutnya biar aplikasi sesuai kebutuhan pengguna dan tujuan bisnis.

4. **Jelaskan konsep UI (User Interface) dan UX (User Experience) dalam konteks pengembangan aplikasi mobile.**
UI (User Interface) itu bagian tampilan aplikasi yang langsung dilihat dan dipakai user, kayak tombol, warna, ikon, dan layout. Tujuannya biar aplikasi enak dilihat dan gampang digunakan.
Sedangkan UX (User Experience) fokus ke pengalaman keseluruhan user pas make aplikasi — apakah alurnya jelas, cepet, dan nyaman dipakai.

Jadi singkatnya, UI ngurus tampilan, UX ngurus perasaan dan pengalaman user pas make aplikasi. Dua-duanya penting biar aplikasi menarik dan nyaman digunakan.

5. **Apa peran Prototyping dalam proses desain aplikasi mobile?**
Prototyping itu tahap buat bikin versi percobaan dari aplikasi sebelum masuk ke pengembangan beneran. Tujuannya biar tim bisa nguji tampilan, alur, dan fungsi dasar aplikasi lebih dulu.
Dari prototype ini, user dan tim bisa kasih feedback supaya desain dan fitur bisa disesuaikan sebelum dibangun penuh.

Singkatnya, prototyping bantu ngurangin kesalahan di tahap akhir dan bikin hasil akhir lebih sesuai kebutuhan pengguna.

6. **Jelaskan apa yang dimaksud dengan High Fidelity Design dan kapan tahap ini dilakukan.**
High Fidelity Design adalah tahap desain yang udah mirip banget sama tampilan akhir aplikasi, lengkap dengan warna, ikon, teks, dan interaksi yang realistis.
Tahap ini biasanya dilakukan setelah wireframe dan prototype disetujui, buat nyiapin tampilan final sebelum proses coding dimulai.

Intinya, high fidelity design jadi jembatan terakhir antara desain dan pengembangan biar hasil akhirnya konsisten sama rencana awal.

7. **Jelaskan tahapan Development & Testing dalam pengembangan aplikasi mobile.**
Tahap Development & Testing itu proses di mana kode aplikasi mulai dibuat sesuai desain dan kebutuhan yang udah ditentuin. Setelah itu, dilakukan testing buat ngecek bug, performa, dan kestabilan aplikasi.
Tujuannya biar aplikasi bisa jalan lancar di berbagai perangkat dan bebas error sebelum dirilis.

Singkatnya, development buat bangun aplikasinya, testing buat mastiin semuanya berfungsi dengan baik.

8. **Apa tujuan dari tahap Deployment dalam siklus hidup aplikasi mobile?**
Tahap Deployment itu proses ngerilis aplikasi ke pengguna, biasanya lewat platform kayak Google Play Store atau App Store.
Di tahap ini, aplikasi yang udah lulus testing bakal dipublikasikan dan siap digunakan.
Tujuannya biar aplikasi bisa dijangkau user secara luas dan mulai dapet feedback dari pengguna asli.

9. **Jelaskan perbedaan antara Maintenance dan Update dalam pengelolaan aplikasi mobile.**
Maintenance itu kegiatan rutin buat ngejaga aplikasi tetap stabil, bebas bug, dan aman setelah dirilis.
Sedangkan Update fokus buat nambahin fitur baru, ningkatin performa, atau ubah tampilan biar makin fresh.

Jadi bedanya, maintenance buat ngerawat aplikasi, update buat ningkatin dan ngembangin aplikasi.

10. **Mengapa penting melakukan User Feedback & Iteration setelah aplikasi dirilis?**
User Feedback & Iteration penting banget karena dari situ pengembang bisa tau pengalaman nyata pengguna pas make aplikasi.
Masukan dari user bantu nemuin bug, kekurangan, atau ide fitur baru.
Hasilnya dipakai buat iteration, alias perbaikan dan pengembangan ulang biar aplikasi makin bagus dan sesuai kebutuhan pengguna.