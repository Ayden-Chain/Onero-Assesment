# Transkrip & Dokumentasi Penggunaan AI

## 1. Ringkasan Alat & Bagian yang Dibantu
- **Gemini:** menjelaskan format/cara kerja Markdown di GitHub meninjau struktur dan kelengkapan draft `README.md`.
- **Claude:** membantu menyusun kerangka analisis Kasus 1 & 2 dan mengecek kelengkapan bukti.
- **ChatGPT:** Membantu merangkum panduan dokumen assessment

---

## 2. Contoh Klaim Penting AI yang Diverifikasi
- **Alat & Sesi:** Claude — Prompt 1 / Respons 1
- **Klaim/Saran AI:** Tiket `IT-01` (PC-A) harus dipisahkan dari insiden induk Portal Operasional (`APP-01` & `APP-02`) dengan prioritas **P2** (bukan P1), serta permintaan restart router tidak langsung dijalankan.
- **Bukti Kasus yang Dicek:** `R02`, `R05`, `R06`, `A01`, `IT-01`, `N01`, `N03`, `N04`, dan `N05`.
- **Keputusan:** **Menerima**
- **Alasan:** Setelah diverifikasi ke dokumen, gejala `IT-01` memang mulai pukul 08:55 (sebelum rilis portal 08:58 di `A01`) dan disebabkan kegagalan resolusi DNS lokal `10.20.0.99` (`N01`, `N03`), sementara `PC-B` di LAN yang sama tetap normal (`N04`), sehingga memenuhi kriteria **P2** (`R02`). Penolakan restart router juga sesuai karena belum ada otorisasi perubahan (`R05`) dan dokumen Word pengguna belum disimpan (`R06`, `N05`).
---

## 3. Transkrip Percakapan Relevan

### Gemini
**Prompt 1:**
> berikut pengerjaannya dalam .md / markdown, berikan cara pengerjaanya

**Respons 1:**
> File `.md` bisa diketik langsung di website GitHub (New repository → Public → Create new file → beri nama `README.md` dan `AI-CHAT.md`, gunakan tab Preview, lalu Commit changes) atau diketik di VS Code lalu di-upload/push ke GitHub. Format dasar Markdown meliputi `#` / `##` untuk judul, `**teks**` untuk tebal, backtick untuk kode bukti, `-` / `1.` untuk daftar, serta format tabel Markdown (`| kolom |`). Setelah commit, cek link repo di mode Incognito untuk memastikan bisa diakses tanpa login.


---

### Claude
**Prompt 1:**
> mengirim seluruh salinan assesment dalam PDF

**Respons 1:**
Deadline-nya besok (Kamis 10 Des, 23.59 WIB), jadi kerjain hari ini. Satu hal penting: AI-CHAT.md wajib memuat satu klaim AI yang *kamu* verifikasi ke bukti. Jadi semua draft dariku harus kamu cek ke kode bukti (A01–A06, N01–N05), jangan langsung ditempel.

**Urutan kerja**

1. Triage 3 tiket
2. Kasus 1: incident report, eskalasi, draft update klien
3. Kasus 2: hipotesis, 4 langkah, pemulihan bersyarat, draft ke pengguna
4. Tabel evaluasi 4 klaim AI
5. Deklarasi AI + AI-CHAT.md
6. Upload repo publik, balas email

Target 900–1.300 kata itu sempit untuk semuanya, jadi tiap bagian harus padat.

**Step 1: Triage**

APP-01 + APP-02 → **satu insiden induk**, dua tiket tetap dipertahankan dan ditautkan (R08). Dasarnya: endpoint dan error sama (503 di /api/work-items), dan probe kantor maupun remote sama-sama 503 (A05), jadi bukan masalah lokasi.

- Prioritas: **P1**. Banyak pengguna (14 + 3, belum dideduplikasi), fungsi utama mati, tanpa workaround (R01, R02).
- Owner: tim aplikasi/on-call aplikasi; lead support koordinasi.
- Status: eskalasi P1, menunggu acknowledgment.
- Aksi: kabari lead + on-call sekarang. Belum ack dalam 5 menit → follow-up via lead ke jalur cadangan.
- Follow-up: update klien tiap 15 menit.

IT-01 → **insiden terpisah**. Mekanismenya beda (DNS di satu PC vs DB pool di server), gejalanya mulai 08:55 (sebelum rilis 08:58), dan N04 eksplisit bukan tes portal.

- Prioritas: **P2**. Satu perangkat, PC-B normal (tidak ada bukti luas), tapi intranet dan webmail terhambat signifikan.
- Owner: IT office/network. Status: ditugaskan, izin perubahan belum ada.
- Aksi: minta pengguna simpan dokumen Word dulu (R06). Jawaban untuk "restart router?": tidak.
- Follow-up: update ≤30 menit.

**Urutan penanganan:** eskalasi portal dulu (kirimnya cuma beberapa menit), baru IT-01. IT-01 yang didelegasikan ke IT office; eskalasi portal tidak boleh menunggu urusan PC.

Jebakan: jangan menulis P1 dengan alasan "rilis 08:58 penyebabnya". Itu korelasi (A01). P1 ditentukan oleh dampak, bukan akar penyebab.

Balas "lanjut" kalau Step 1 sudah kamu cek, lalu kita masuk Step 2.

### ChatGPT 
**Prompt 1:**
> Saya sedang mengerjakan **Take-Home Assessment untuk posisi Technical Support Intern di ONERO Solutions**. Dokumen assessment cukup panjang dan ada beberapa bagian yang masih belum saya pahami.
Saya ingin meminta bantuan untuk memahami panduan dan instruksi assessment tersebut dengan bahasa yang sederhana dan mudah dimengerti. Tolong jelaskan secara step by step, mulai dari tujuan assessment, apa saja yang harus dikerjakan, di mana saya harus mengerjakannya, dan bagaimana cara menyelesaikannya.
Gunakan bahasa Indonesia yang santai, sopan, dan tidak terlalu formal. Usahakan penjelasannya padat dan langsung ke inti, tetapi tetap mencakup informasi penting. Jika ada istilah teknis yang sulit dipahami, bantu jelaskan dengan contoh atau analogi sederhana agar saya benar-benar mengerti, bukan hanya sekadar mengikuti jawaban.

**Respons 1:**
> Oke! Aku sudah membaca seluruh dokumen ONERO – Take-home Assessment: Internship Technical Support (10 halaman).
Inti assessment ini adalah menguji cara berpikir kamu sebagai seorang Technical Support Intern:
Bisa memahami masalah dari laporan pengguna.
Bisa membaca bukti teknis seperti log, IP address, DNS, dan HTTP status.
Bisa menentukan tingkat prioritas masalah.
Bisa menentukan siapa yang harus menangani masalah.
Bisa memberikan solusi yang aman tanpa melakukan perubahan sembarangan.
Bisa berkomunikasi dengan pengguna dan tim teknis secara profesional.
Jadi, yang dinilai bukan sekadar seberapa jago kamu coding, tetapi bagaimana kamu menganalisis masalah dan mengambil keputusan berdasarkan bukti.
ONERO.pdf
1. Sebenarnya kamu diminta mengerjakan apa?
Bayangkan kamu diterima sebagai Technical Support Intern di ONERO Solutions.
Suatu hari ada beberapa pengguna yang melaporkan masalah. Supervisor memberikan kamu kumpulan laporan, log, dan hasil pemeriksaan komputer.
Tugas kamu adalah bertindak seperti intern yang menerima laporan tersebut.
Ada 2 kasus utama dan 3 tiket masalah.
Gambaran assessment
Kasus 1 · Application Support
Portal Operasional mengalami gangguan
Pengguna kantor tidak bisa membuka daftar pekerjaan.
Pengguna remote juga mengalami masalah.
Terdapat HTTP 503 dan indikasi masalah koneksi database.
Kamu harus melakukan triage dan eskalasi.
Kasus 2 · IT Support / Network
Satu komputer tidak bisa mengakses intranet
PC-A tidak bisa membuka intranet dan webmail.
PC-B di sebelahnya normal.
Ada indikasi konfigurasi DNS PC-A bermasalah.
Kamu harus menganalisis dan mengusulkan langkah pemeriksaan yang aman.
Evaluasi AI
Mengevaluasi 4 pernyataan AI
Kamu harus menentukan apakah empat saran AI benar, salah, atau belum cukup bukti.
2. Penjelasan setiap bagian yang harus kamu kerjakan
Aku sederhanakan berdasarkan urutan pengerjaan yang diminta dokumen.
A. Tabel Triage – 3 tiket
Triage adalah proses mengidentifikasi masalah, menentukan prioritas, dan menentukan siapa yang harus menangani.
Ada tiga tiket:
Tiket
Masalah
APP-01
Portal error di kantor (14 pengguna dilaporkan)
APP-02
Portal error dari rumah (3 pengguna dilaporkan)
IT-01
PC-A tidak bisa mengakses intranet

Kamu harus mengisi informasi berikut untuk setiap tiket:
Incident group: Apakah masalah ini berkaitan dengan insiden yang sama?
Priority: P1, P2, atau P3?
Reason: Kenapa memilih prioritas tersebut?
Owner: Tim mana yang harus menangani?
Status: Kondisi tiket sekarang.
Next action: Apa tindakan selanjutnya?
Follow-up: Kapan harus melakukan update?
Contoh sederhana:
APP-01 dan APP-02 kemungkinan besar berkaitan dengan gangguan Portal Operasional yang sama karena keduanya mengalami HTTP 503 dan terdapat bukti kegagalan dari dua lokasi.
Namun, keduanya tetap harus dipertahankan sebagai tiket terpisah.
B. Kasus 1 – Portal Operasional
Di sini kamu harus membuat tiga output.
1. Incident Report + Draft Eskalasi
Artinya kamu membuat laporan resmi untuk disampaikan kepada supervisor dan tim aplikasi.
Isinya:
Kapan gangguan mulai teramati?
Berapa banyak pengguna terdampak?
Apa bukti teknis yang ditemukan?
Apa dugaan penyebab utama?
Apa kemungkinan penyebab alternatif?
Informasi tambahan apa yang dibutuhkan?
Tim mana yang harus dihubungi?
Apa tindakan yang kamu minta dari tim tersebut?
Bagaimana memastikan layanan benar-benar pulih?
2. Tindakan awal yang aman
Kamu harus menjelaskan apa yang bisa dilakukan intern tanpa melakukan perubahan berisiko.
Misalnya dokumentasi error, mempertahankan bukti log, dan segera melakukan eskalasi.
3. Draft Update Klien
Buat pesan sekitar 60–100 kata untuk memberitahu pengguna bahwa masalah sedang ditangani.
Jangan menjanjikan waktu pemulihan jika belum ada bukti.
C. Kasus 2 – Komputer Tidak Bisa Mengakses Layanan Internal
Di sini kamu diminta menganalisis masalah PC-A.
Kamu harus mengerjakan empat hal:
Memasukkan tiket IT-01 ke tabel triage dan menentukan urutan penanganan kedua kasus.
Menentukan maksimal dua hipotesis penyebab masalah berdasarkan bukti.
Mengusulkan maksimal empat langkah pemeriksaan beserta tujuan, kemungkinan hasil, izin, dan risiko.
Membuat opsi pemulihan bersyarat dan draft respons kepada pengguna sebanyak 60–100 kata.
Penting: Kamu tidak diminta benar-benar mengubah DNS atau merestart router. Kamu hanya membuat rencana tindakan yang membutuhkan persetujuan pihak berwenang.
D. Evaluasi 4 Klaim AI
Bagian ini menguji apakah kamu bisa berpikir kritis terhadap jawaban AI.
Kamu harus mengevaluasi empat klaim berikut:
Kode
Pernyataan AI
AI-1
Portal sudah pulih karena /healthz menghasilkan HTTP 200.
AI-2
Ping gateway berhasil berarti DNS sehat.
AI-3
Langsung mengganti DNS ke publik dan restart router tanpa izin.
AI-4
Rilis aplikasi pukul 08:58 pasti menjadi penyebab utama.

Untuk setiap klaim, kamu harus menulis:
Setuju / Tidak setuju / Belum cukup bukti.
Alasan.
Kode bukti pendukung.
Alternatif tindakan yang aman.
Bagian ini cukup penting karena mereka ingin melihat apakah kamu bisa membedakan fakta dan asumsi.
3. Di mana dan bagaimana cara mengerjakannya?
Nah, ini bagian yang mungkin paling membingungkan.
Tidak perlu coding
Kamu hanya perlu membuat repository GitHub publik yang berisi dokumen Markdown.
Artinya, kamu tidak perlu membuka VS Code untuk membuat aplikasi, menjalankan terminal, atau membuat server.
Dokumen yang harus dikumpulkan:
GitHub Repository
Public
onero-takehome-assessment/
README.md
Wajib
Semua jawaban assessment kamu.
AI-CHAT.md
Jika menggunakan AI
Prompt, respons AI yang relevan, nama alat, dan verifikasi hasil AI.
Apa itu README.md dan AI-CHAT.md?
README.md: Dokumen utama berisi seluruh jawaban assessment kamu.
AI-CHAT.md: Catatan penggunaan AI. Karena kita menggunakan ChatGPT untuk membantu assessment, kamu perlu membuat file ini juga.
Kamu bisa membuat kedua file tersebut langsung melalui website GitHub.
Buka GitHub.
4. Susunan README.md yang harus kamu buat
Supaya tidak bingung, ini struktur yang aku sarankan. Ikuti urutan ini ketika menyusun jawaban:
README.md – Assessment
1. Ticket Triage
Tabel berisi APP-01, APP-02, dan IT-01.
2. Case 1 – Portal Operational Incident
Incident analysis
Incident report
Escalation draft
Client update
3. Case 2 – Internal Network Access
Problem analysis
Root cause hypotheses
Proposed investigation steps
Conditional recovery plan
User response
4. AI Claim Evaluation
Tabel evaluasi AI-1 sampai AI-4.
5. AI Usage Declaration
Jelaskan penggunaan AI dan bagian mana yang dibantu.
AI-CHAT.md
Prompt yang kamu gunakan.
Respons ChatGPT yang relevan.
Contoh verifikasi satu klaim penting.
Keputusan kamu: menerima, mengubah, atau menolak saran AI beserta alasannya.
Target panjang jawaban: sekitar 900–1.300 kata, tidak termasuk transkrip AI.
5. Hal-hal penting yang harus kamu perhatikan
Ada beberapa aturan yang menurutku sangat penting agar jawabanmu tidak salah arah.
Aturan
Maksudnya
Jangan coding
Tidak ada implementasi program.
Jangan melakukan perbaikan nyata
Semua kasus adalah simulasi.
Jangan mengarang hasil tes
Gunakan hanya bukti yang diberikan.
Pisahkan fakta dan hipotesis
Jangan menyebut dugaan sebagai kepastian.
Jangan melakukan perubahan tanpa izin
Terutama DNS, router, dan perangkat.
Jangan mengklaim sistem pulih
Harus ada bukti validasi.
Jaga privasi
Jangan unggah data pribadi ke GitHub publik.

Satu hal lagi: dokumen menyebut deadline Kamis, 10 Desember 2026 pukul 23.59 WIB. Jadi, karena hari ini tanggal 10 Desember, kita perlu mengatur pengerjaan dengan efisien.
Setelah selesai:
Pastikan repository GitHub bisa diakses publik.
Pastikan kedua file sudah diunggah.
Balas email undangan assessment dengan tautan repository.
ONERO.pdf
6. Bagaimana aku menyarankan kita mengerjakannya?
Menurutku, jangan langsung menulis README.md dari awal. Kita kerjakan secara bertahap supaya kamu memahami alasan di balik setiap jawaban dan bisa mempertanggungjawabkannya saat interview.
Aku sarankan urutannya seperti ini:
Roadmap pengerjaan
Tahap 1 – Memahami bukti teknis
Kita pelajari arti HTTP 503, database connection pool, DNS, IP address, ping, dan TCP 443.
Tahap 2 – Membuat tabel triage
Kita tentukan prioritas P1/P2, owner, status, dan tindakan berikutnya untuk ketiga tiket.
Tahap 3 – Menyelesaikan Kasus 1
Kita susun analisis gangguan portal, incident report, eskalasi, dan pesan klien.
Tahap 4 – Menyelesaikan Kasus 2
Kita analisis masalah DNS PC-A, membuat hipotesis, langkah pemeriksaan, dan rencana pemulihan.
Tahap 5 – Evaluasi AI
Kita jawab empat klaim dengan bukti dari dokumen.
Tahap 6 – Finalisasi
Kita susun README.md dan AI-CHAT.md, lalu upload ke GitHub.
7. Istilah teknis yang perlu kamu pahami dahulu
Sebelum mulai mengerjakan, ada beberapa istilah yang akan sering muncul:
Istilah
Pengertian sederhana
HTTP 503
Server tidak bisa melayani permintaan sementara.
Database
Tempat aplikasi menyimpan dan mengambil data.
Connection Pool
Kumpulan koneksi database yang tersedia untuk aplikasi.
DNS
Sistem yang menerjemahkan nama domain menjadi IP address.
IP Address
Alamat identitas perangkat di jaringan.
Gateway
Jalur keluar perangkat menuju jaringan lain.
Ping
Mengecek apakah perangkat merespons ICMP.
TCP 443
Koneksi jaringan ke port HTTPS.
Incident
Gangguan yang menghambat layanan.
Escalation
Meneruskan masalah ke tim yang memiliki wewenang/keahlian.
Triage
Mengidentifikasi, mengelompokkan, dan menentukan prioritas masalah.

Saran dariku: kita jangan hanya membuat jawaban yang terlihat profesional. Kita harus memastikan kamu benar-benar mengerti mengapa suatu tiket P1, mengapa DNS dicurigai, dan mengapa restart router bukan solusi pertama.
Dengan begitu, hasil assessment kamu tidak sekadar bagus di atas kertas, tetapi juga menunjukkan kemampuan berpikir seorang Technical Support Intern.
Kita mulai dari Tahap 1: memahami bukti teknis pada Kasus 1 dan Kasus 2, satu per satu. Setelah itu baru kita susun jawaban finalnya bersama-sama.


