# Panduan Lengkap Bina Slide Progress Update (CDCS2666A)

> **Fail ini disediakan untuk ahli kumpulan & Antigravity AI.**
> Selepas `git pull`, ikut arahan di bawah (atau terus guna **Master Prompt** di bahagian paling bawah fail ini dalam Antigravity).

---

## 1. Keperluan Tugasan (Dari Pengumuman Pensyarah)

- **Tarikh Akhir:** **10:00 PM, Jumaat 18 Disember 2026**
- **Format Hantaran:**
  1. `Group X_CDCS2666A_PROGRESS.pdf` *(gantikan `X` dengan nombor kumpulan anda — eksport daripada slide HTML ke PDF 16:9)*
  2. `Group X_CDCS2666A_PROGRESS.rmp` *(salin & tukar nama daripada `MAE_Review_Text_Processing.rmp`)*
- **Tempat Hantar:** Folder kumpulan masing-masing di SharePoint **GROUP PROJECT**.

### 3 Bahagian Wajib Ada Dalam Slide:
1. **Introduction** — Pengenalan projek, objektif, dan masalah/isu yang ingin diselesaikan melalui *sentiment analysis* aplikasi Maybank MAE.
2. **Data Scraping Process** — Cara pengumpulan data ulasan Google Play Store, tools/kaedah yang digunakan, dan contoh/screenshot hasil scraping.
3. **Text Processing** — Langkah-langkah pembersihan & pemprosesan teks dalam Altair AI Studio (RapidMiner), penerangan **SETIAP operator** (tujuan + cara ia memproses data) dalam bahasa yang sangat mudah difahami, berserta screenshot workflow.

---

## 2. Aset & Fail Yang Sudah Ada Dalam Repo

| Fail | Kegunaan Untuk Slide |
| :--- | :--- |
| `MAE_Google_Play_Review__22336289.xlsx` | Dataset sebenar: **1,180 ulasan** Google Play aplikasi Maybank MAE (`Name`, `Star Rating`, `Helpful Review`, `Review`, `Date Of Review`). |
| `MAE_Review_Text_Processing.rmp` | Proses Altair AI Studio lengkap sehingga **Text Processing** (rujukan utama untuk Progress Update). |
| `MAE_Review_Process.rmp` | Proses penuh termasuk **Model Evaluation** (SVM 92.69% — simpan untuk pembentangan akhir nanti). |
| `text process gambar.png` | Screenshot workflow utama **Preprocessing + Process Documents from Data** (sudah sedia untuk dimasukkan ke slide). |
| `process docs from data.png` | Screenshot 5 operator di dalam **Process Documents from Data** (sudah sedia untuk dimasukkan ke slide). |
| `images/` (`amir.jpeg`, `azib.jpeg`, `daniel.jpeg`, `eqhlas.jpeg`, `README.txt`) | Gambar potret 400x400, nama penuh, dan no. pelajar kesemua 4 ahli kumpulan untuk Slide 1 (Cover). |
| `ref1.html`, `ref2.html`, `ref3.html` | 3 contoh reka bentuk slide HTML untuk rujukan layout, tema, dan butang **Export PDF**. |

---

## 3. Gambar / Maklumat Yang Ahli Kumpulan Perlu Tambah (Jika Belum Ada)

Antigravity AI akan letakkan ruang khas (*placeholder* kemas) jika gambar ini belum ada, jadi ahli kumpulan hanya perlu ambil screenshot dan gantikan:
1. **Screenshot Proses Data Scraping** (contoh: paparan Google Play Store / extension atau skrip scraper / paparan Google Sheets `MAE_Google_Play_Review__22336289`).
2. *(Pilihan)* **Nombor Kumpulan & Nama Pensyarah** di Slide 1 (Cover) dan screenshot panel **Parameters** untuk operator tertentu (contoh: `Map` atau `Process Documents from Data`) jika mahu tunjuk tetapan secara terperinci.

---

## 4. Arahan Reka Bentuk Slide (Mesti Lagi Cantik Dari `ref1.html`, `ref2.html`, `ref3.html`)

Bina satu fail HTML **self-contained** (contohnya `index.html`, semua CSS & JS di dalam satu fail supaya terus jalan tanpa rosak apabila dibuka di mana-mana browser).

### Tema, Konsep & Visual (Mesti Mengatasi `ref1.html`, `ref2.html`, `ref3.html`):
- **Konsep Keseluruhan Lebih Premium:** Jangan sekadar tiru `ref1.html`, `ref2.html`, atau `ref3.html` — gabungkan kekuatan terbaik ketiga-tiganya (struktur kemas `ref3.html`, kekemasan tipografi `ref2.html`, dan tema Light/Dark + kontras moden `ref1.html`) dan tingkatkan lagi dari segi susun atur ruang (*visual hierarchy*), kedalaman kad (*glassmorphism + subtle border glow*), serta keharmonian warna.
- **Tema Maybank MAE Modern:** Gabungan latar gelap premium (*Deep Obsidian / Slate* `#0B1120` & `#111827`) dengan aksen **Maybank Gold (`#FFC600`)**, **Amber (`#F59E0B`)**, dan **Emerald/Rose** untuk sentimen Positive/Negative *(wajib ada butang Light/Dark toggle seperti `ref1.html`)*.
- **Tipografi:** `Space Grotesk` / `Sora` untuk tajuk + `Plus Jakarta Sans` untuk isi + `IBM Plex Mono` untuk nama operator & nombor.

### Responsive Mobile View (Wajib Kemas di Telefon & Web):
- **Susun Atur Fleksibel (`@media (max-width: 768px)`):** Semua grid 2–4 kolum (kad ahli kumpulan, kad operator, perbandingan sebelum/selepas) automatik bertukar ke susunan 1 kolum dengan *padding* dan saiz fon yang selesa dibaca di telefon — **tiada teks terpotong atau *horizontal overflow***.
- **Slide Boleh Tatal di Skrin Kecil:** Pada mobile, kandungan slide yang panjang boleh *scroll* menegak dengan lancar di dalam viewport.
- **Navigasi Mesra Sentuhan:** Butang Prev/Next bersaiz mudah tekan + sokongan **touch swipe kiri/kanan** (`touchstart` / `touchend`) untuk tukar slide di telefon, serta sidebar index yang kemas sebagai *drawer* pada skrin kecil.

### Transition, Motion & Animation (Naik Taraf Dari Reference):
1. **Smooth Directional Slide Transitions:** Gunakan `cubic-bezier(0.22, 1, 0.36, 1)` dengan gabungan *fade + slight slide + subtle scale* apabila bertukar slide.
2. **Staggered Entrance Animations:** Setiap kad, langkah pipeline, dan poin muncul satu demi satu (`animation-delay` bertingkat: `80ms`, `160ms`, `240ms`, ...) setiap kali slide dibuka.
3. **Interactive Pipeline Explorer (Untuk Bahagian Text Processing):** Pengguna boleh klik atau *hover* pada setiap blok operator untuk melihat contoh transformasi ayat sebenar (sebelum $\rightarrow$ selepas) secara interaktif!
4. **Ambient Motion & Micro-Interactions:** Latar belakang dengan *subtle animated gradient glow*, kad dengan *hover lift + gold border glow*, dan *animated progress bar* di bahagian atas.
5. **Navigasi Lengkap:**
   - Kekunci anak panah `←` / `→`, `Space`, dan klik butang Prev/Next.
   - Sidebar / Slide Index (`M`) seperti `ref3.html`.
   - Mod **Fullscreen (`F`)** dan **Speaker Notes (`S`)** (skrip ringkas untuk pembentang).
6. **Clean 16:9 Export PDF (`@media print`):**
   - Wajib ada butang **`Export PDF`** di bar atas.
   - Dalam `@media print`, matikan semua animasi (`animation: none !important; opacity: 1 !important; transform: none !important;`), paksa setiap `<section class="slide">` berada pada `page-break-after: always;` dengan saiz `@page { size: 16in 9in; margin: 0; }` supaya hasil PDF **`Group X_CDCS2666A_PROGRESS.pdf`** keluar bersih, penuh 16:9, dan tidak terpotong.

---

## 5. Kandungan Slide (Bahasa Mudah, Tiada Jargon Rumit, Ada Contoh Sebenar)

> **Prinsip penulisan:** Terangkan seolah-olah bercakap dengan orang yang baru pertama kali belajar data mining. Setiap operator mesti ada **(1) Apa dia buat** dan **(2) Contoh mudah**.

### Slide 1: Cover Page
- Tajuk: **Sentiment Analysis of Maybank MAE App Reviews**
- Subtajuk: *ISP610 Group Project Progress Update*
- Info: **CDCS2666A** *(isi nombor kumpulan anda)* | Tarikh: Disember 2026
- **Kad Ahli Kumpulan (dengan gambar potret 400x400 dari `images/`):**
  1. **MUHAMMAD AMIR HAKIM BIN NOORZAH** (`2025159215`) — `images/amir.jpeg`
  2. **MUHAMMAD AMIR AZIB BIN MASRI** (`2025101653`) — `images/azib.jpeg`
  3. **MUHAMMAD DANIEL FARHAN BIN AHMAD YUNUS** (`2025119525`) — `images/daniel.jpeg`
  4. **EQHLAS FIDDEEN BIN EDDIE FUAD** (`2025137227`) — `images/eqhlas.jpeg`

### Slide 2: Section 1 — Introduction & Problem Statement
- **Apa projek ini?** Kami mengumpul dan menganalisis ulasan pengguna aplikasi **Maybank MAE** di Google Play Store untuk memahami perasaan pengguna (Puas Hati vs Tidak Puas Hati).
- **Masalah sebenar (Why?):**
  - Ribuan ulasan masuk setiap bulan — mustahil untuk staf baca satu per satu secara manual.
  - Sukar untuk kenal pasti isu utama dengan cepat (contoh: app *crash* selepas kemas kini, masalah *Secure2u*, atau sekatan *developer mode*).
- **Objektif Projek:**
  1. Mengumpul ulasan pengguna sebenar daripada Google Play Store (*Data Scraping*).
  2. Membersihkan dan menukar teks ulasan yang bersepah kepada data terstruktur (*Text Processing*).
  3. Mengelaskan sentimen ulasan kepada **Positive** atau **Negative** secara automatik.

### Slide 3: Section 2 — Data Scraping Process
- **Sumber Data:** Halaman ulasan aplikasi **Maybank MAE** di Google Play Store.
- **Aliran Kerja Scraping:**
  1. Buka halaman Google Play Store MAE App.
  2. Guna tool scraping *(isi nama tool yang kumpulan guna, cth: Instant Data Scraper / Web Scraper / Python)* untuk tarik ulasan pengguna secara automatik.
  3. Simpan ke dalam **Google Sheets** dan muat turun sebagai **Microsoft Excel (`.xlsx`)** (`MAE_Google_Play_Review__22336289.xlsx`) supaya koma dan perenggan dalam ulasan tidak lari.
- **Ringkasan Dataset:**
  - **1,180 baris ulasan**
  - **5 kolum:** `Name`, `Star Rating`, `Helpful Review`, `Review`, `Date Of Review`
  - **Taburan Bintang Asal:** 1★ (727), 2★ (113), 3★ (110), 4★ (46), 5★ (184)
- **Visual:** Ruang screenshot proses scraping + contoh jadual Google Sheets.

### Slide 4: Section 3 — Text Processing Overview (Gambaran Keseluruhan)
- **Kenapa kena buat Text Processing?**
  - Ayat manusia bersepah (ada huruf besar, simbol `!!!`, kata sambung macam `the`, `and`, dan nama pengguna berulang). Komputer hanya faham nombor, bukan ayat mentah.
- **Visual Utama:** Paparkan screenshot **`text process gambar.png`** di tengah/kiri dengan label ringkas 2 fasa:
  - **Fasa A (Pembersihan Jadual):** Operator 1 hingga 9 (buang data kosong/duplicate, pilih kolum penting, tukar bintang kepada `positive`/`negative`).
  - **Fasa B (Pengisar Ayat):** Operator 10 `Process Documents from Data` (pecahkan ayat kepada perkataan penting).

### Slide 5: Fasa A — Pembersihan Data (Operator 1 hingga 5)
Terangkan dalam kad mudah + contoh:
1. **`Retrieve MAE_Review_Dataset`**
   - *Kerja:* Buka dan muatkan fail Excel 1,180 ulasan ke dalam Altair AI Studio.
   - *Ibarat:* Mengambil buku nota ulasan dari rak untuk mula membaca.
2. **`Filter Examples`** (`Review is not missing`)
   - *Kerja:* Buang baris yang ruangan ulasannya kosong.
   - *Contoh:* Kalau orang bagi bintang tapi tak tulis apa-apa, kita buang sebab tiada teks untuk dikaji.
3. **`Remove Duplicates`** (`attribute: Name`)
   - *Kerja:* Buang nama pengguna yang sama jika mereka komen lebih daripada sekali (1,180 $\rightarrow$ **1,176** ulasan unik).
   - *Contoh:* Supaya satu orang yang marah tak dikira 2–3 kali dalam analisis.
4. **`Select Attributes`** (`exclude: Name, Helpful Review, Date Of Review`)
   - *Kerja:* Simpan kolum **`Star Rating`** dan **`Review`** sahaja; buang nama orang, tarikh, dan jumlah *helpful*.
   - *Kenapa:* Nama orang dan tarikh tak menentukan sama ada ayat tu memuji atau mengadu.
5. **`Map`** (`Star Rating` $\rightarrow$ `positive` / `negative`)
   - *Kerja:* Tukar 5 jenis bintang kepada 2 kumpulan mudah:
     - `1, 2, 3 stars` $\rightarrow$ **`negative`** *(950 ulasan)*
     - `4, 5 stars` $\rightarrow$ **`positive`** *(230 ulasan)*
   - *Kenapa 3 bintang masuk `negative`?* Kerana semakan data menunjukkan kebanyakan pemberi 3 bintang masih mengadu masalah app (contoh: *"Disappointed with the latest update..."*).

### Slide 6: Fasa A (Sambungan) — Persediaan Label & Teks (Operator 6 hingga 9)
6. **`Rename`** (`Star Rating` $\rightarrow$ `sentiment`)
   - *Kerja:* Tukar nama tajuk kolum daripada `Star Rating` kepada `sentiment` supaya lebih kemas dan jelas maksudnya.
7. **`Nominal to Binominal`** (`sentiment`)
   - *Kerja:* Mengesahkan kepada sistem bahawa kolum `sentiment` sekarang hanya ada **2 pilihan jawapan** (`positive` atau `negative`), bukan 5 lagi.
   - *Kenapa:* Supaya model klasifikasi (seperti SVM) tahu ini masalah 2-pilihan dan tiada amaran ralat.
8. **`Set Role`** (`sentiment` $\rightarrow$ `label`)
   - *Kerja:* Menanda kolum `sentiment` sebagai **"Jawapan Sebenar" (Target)**.
   - *Ibarat:* Memberitahu komputer: *"Ini kolum jawapan yang awak kena belajar teka."*
9. **`Nominal to Text`** (`Review`)
   - *Kerja:* Tukar jenis data kolum `Review` daripada kategori pendek (`nominal`) kepada teks panjang (`text`).
   - *Kenapa:* Operator pemprosesan teks hanya boleh membaca kolum jenis `text`.

### Slide 7: Fasa B — `Process Documents from Data` (Operator 10 + 5 Langkah Dalamnya)
- **Visual:** Paparkan screenshot **`process docs from data.png`**.
- **Tetapan Luar (`Process Documents from Data`):**
  - **`TF-IDF` (Term Frequency – Inverse Document Frequency):** Memberi markah tinggi kepada perkataan yang penting untuk satu ulasan, dan markah rendah kepada perkataan yang terlalu biasa muncul di mana-mana.
  - **`Prune Method: Percentual` (`below 2.0%`–`3.0%`, `above 60.0%`):**
    - Buang perkataan yang **terlalu jarang** (muncul bawah 2% ulasan — mungkin *typo* atau nama pelik).
    - Buang perkataan yang **terlalu kerap** (muncul atas 60% ulasan — contoh perkataan `"app"` atau `"maybank"` yang ada dalam hampir semua komen, jadi tak membantu bezakan positif atau negatif).
- **5 Operator di Dalam (Contoh langsung pada ayat: `"App keeps CRASHING!!! It is terrible."`):**
  1. **`Transform Cases`** (`lower case`): Tukar semua huruf jadi kecil $\rightarrow$ `"app keeps crashing!!! it is terrible."` *(supaya `CRASH` dan `crash` dikira sama)*.
  2. **`Tokenize`** (`non letters`): Potong ayat menjadi perkataan satu per satu & buang tanda baca/nombor $\rightarrow$ `["app", "keeps", "crashing", "it", "is", "terrible"]`.
  3. **`Filter Stopwords (English)`**: Buang kata sambung biasa yang tiada emosi $\rightarrow$ buang `"it"`, `"is"` $\rightarrow$ tinggal `["app", "keeps", "crashing", "terrible"]`.
  4. **`Filter Tokens (by Length)`** (`min: 3`, `max: 15`): Buang perkataan terlalu pendek (<3 huruf seperti `"ok"`, `"to"`) atau terlalu panjang (>15 huruf seperti pautan/perkataan rosak).
  5. **`Stem (Snowball)`** (`English`): Tukar perkataan kepada kata dasar $\rightarrow$ `"keeps"` $\rightarrow$ `"keep"`, `"crashing"` $\rightarrow$ `"crash"`, `"terrible"` $\rightarrow$ `"terribl"`. *(Supaya `crash`, `crashed`, `crashing` dikira sebagai 1 makna yang sama!)*.

### Slide 8: Live Example (Dari Ayat Mentah ke Data Bersih) + Kesimpulan Progress
- Tunjukkan satu **jadual perbandingan sebelum vs selepas** yang jelas:
  - **Input Mentah:** `Name: Alvin Mah` | `1 star` | `"After installing the app, it keeps on CRASHING before I could login!!"`
  - **Selepas Preprocessing & Text Processing:** Label = `negative` | Kata kunci bersih = `instal`, `keep`, `crash`, `befor`, `login` (dengan skor TF-IDF).
- **Status Semasa Projek:**
  - Data Scraping: **Selesai** (1,180 ulasan)
  - Text Processing: **Selesai** (`MAE_Review_Text_Processing.rmp`)
  - Langkah Seterusnya: Pemodelan & Penilaian (*Model Evaluation* dengan Cross Validation).

---

## 6. Master Prompt Untuk Ahli Kumpulan (Copy & Paste ke Antigravity)

> **Arahan untuk ahli kumpulan:**
> 1. Buka terminal dan jalankan `git pull` untuk dapatkan semua fail terkini.
> 2. Buka folder projek ini dalam **Antigravity**.
> 3. Copy dan paste prompt di bawah ini ke dalam chat Antigravity anda:

```text
Baca fail SLIDE_INSTRUCTIONS.md, images/README.txt, ref1.html, ref2.html, ref3.html, MAE_Review_Text_Processing.rmp, text process gambar.png, dan process docs from data.png dalam workspace ini.

Tugas anda ialah membina satu fail slide pembentangan HTML5 yang lengkap dan self-contained bernama `index.html` untuk Progress Update projek kami (Kelas CDCS2666A: Sentiment Analysis of Maybank MAE App Reviews).

Syarat wajib:
1. Ikut semua struktur slide, fakta dataset, dan penerangan mudah (zero-jargon, mesra pemula, ada contoh sebenar) seperti dalam `SLIDE_INSTRUCTIONS.md`.
2. Reka bentuk, tema, dan konsep keseluruhan mesti JAUH LEBIH CANTIK daripada `ref1.html`, `ref2.html`, dan `ref3.html` dari segi visual (tema Maybank MAE Gold + Deep Obsidian dengan butang Light/Dark mode), visual hierarchy, transition slide yang licin, staggered entrance animations, dan interaktif pipeline untuk bahagian Text Processing.
3. Wajib **100% responsive untuk Web View DAN Mobile View**: pada skrin telefon (`<= 768px`), grid automatik jadi 1 kolum tanpa horizontal overflow, slide boleh scroll dengan selesa, butang mesra sentuhan, dan menyokong *touch swipe* kiri/kanan untuk tukar slide.
4. Pada Slide 1 (Cover), paparkan kesemua 4 kad ahli kumpulan lengkap dengan gambar potret mereka (`images/amir.jpeg`, `images/azib.jpeg`, `images/daniel.jpeg`, `images/eqhlas.jpeg`), nama penuh, dan no. pelajar daripada `images/README.txt`.
5. Masukkan gambar sebenar `text process gambar.png` dan `process docs from data.png` pada slide Text Processing, dan sediakan kotak placeholder yang kemas untuk screenshot Data Scraping supaya saya hanya perlu isi/ganti gambar sahaja.
6. Sediakan navigasi penuh (arrow keys, touch swipe, progress bar, sidebar index, fullscreen `F`, speaker notes `S`) dan butang `Export PDF` yang menggunakan `@media print` 16:9 bersih (tanpa animasi tersekat) supaya saya boleh terus eksport menjadi `Group X_CDCS2666A_PROGRESS.pdf`.
7. Selepas siap, beritahu saya bahagian mana yang masih perlukan screenshot atau maklumat tambahan daripada saya.
```
