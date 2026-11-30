# Aturan Agen — Proyek Preprint Ilmiah (`Research/`)

## 1. Identitas dan Tujuan Proyek

- Direktori `Research/` memuat naskah *preprint* ilmiah berbahasa Inggris (menggunakan template LaTeX `arxiv.sty`) yang diadaptasi dari penelitian Tugas Akhir S1 Informatika Universitas Telkom:
  - **Judul Bahasa Inggris:** *Reliability Analysis of LLM-as-a-Judge under Prompt and Answer Position Variations in Indonesian*
  - **Judul Bahasa Indonesia (Skripsi):** *Analisis Reliabilitas LLM-as-a-Judge pada Variasi Prompt dan Posisi Jawaban dalam Bahasa Indonesia*
- Peran agen adalah membantu penulisan naskah ilmiah, penyusunan tabel/grafik publikasi, pengelolaan sitasi LaTeX/BibTeX, penyuntingan gaya bahasa akademik, serta verifikasi konsistensi terhadap bukti eksperimen tanpa menggantikan tanggung jawab akademik penulis.
- Selalu periksa struktur berkas di `Research/` dan konteks penelitian sebelum mengedit. Jangan mengasumsikan isi berkas, hasil eksperimen, atau perintah kompilasi yang belum diperiksa.

---

## 2. Bahasa Komunikasi dan Bahasa Naskah

- **Komunikasi dengan Pengguna:** Gunakan **Bahasa Indonesia** untuk seluruh diskusi, penjelasan analisis, rencana kerja, dan laporan kemajuan.
- **Teks Naskah (`Research/`):** Gunakan **Bahasa Inggris akademik (US English)** yang lugas, presisi, dan sesuai konvensi publikasi ML/NLP internasional (NeurIPS/ACL/EMNLP/arXiv).
- **Teks *Prompt* dan Data Bahasa Indonesia di dalam Naskah:** Pertahankan teks *prompt* evaluasi (P1, P2, P3) serta kutipan sampel dataset `IndoPref` dalam **Bahasa Indonesia** aslinya agar kesetiaan eksperimen terjaga, disertai terjemahan ringkas (*English gloss*) atau penjelasan fungsional dalam Bahasa Inggris bila diperlukan bagi pembaca internasional.
- Pertahankan nama model (`Qwen/Qwen3-32B`), nama dataset (`IndoPref`, `davidanugraha/IndoPref`), parameter teknis (`do_sample=False`, `torch.bfloat16`, `enable_thinking=False`), dan kunci sitasi sesuai bentuk aslinya.

---

## 3. Sumber Kebenaran (*Source of Truth*) dan Penanganan Konflik

Jangan menganggap satu berkas sebagai otoritas untuk semua hal. Gunakan hirarki sumber berikut:

1. **Ruang Lingkup, Desain Eksperimen, dan Substansi Penelitian:**
   - Acuan utama: `../Laporan/.knowledge-base/PROJECT_KNOWLEDGE_BASE.md` dan `../.knowledge-base/PROJECT_KNOWLEDGE_BASE.md`.
   - Naskah bab skripsi yang telah terverifikasi: `../Laporan/Bab/Bab1_Pendahuluan.tex`, `../Laporan/Bab/Bab2_KajianPustaka.tex`, `../Laporan/Bab/Bab3_Metodologi.tex`, `../Laporan/Bab/Bab4_HasilDanPembahasan.tex`, dan `../Laporan/Bab/Bab5_KesimpulanDanSaran.tex`.
2. **Data dan Hasil Eksperimen Aktual:**
   - Verifikasi langsung dari artefak eksperimen, skrip/notebook evaluasi, dan berkas hasil di repository (misalnya `../.knowledge-base/08_Datasets/` atau `../UI/data/results/`).
   - Jangan pernah mengisi atau menebak angka *accuracy*, Cohen's $\kappa$, *flip rate*, nilai $\chi^2$, atau *p-value* yang belum tersedia di artefak hasil aktual.
3. **Literatur Ilmiah dan Bibliografi:**
   - Gunakan basis data pustaka terverifikasi di `../Laporan/DaftarPustaka/Referensi.bib` dan matriks literatur `../Laporan/.knowledge-base/Literature_Review_Matrix.md` untuk menyinkronkan `Referensi/referensi.bib`.
   - Periksa sumber primer di `../Literatur/` sebelum membuat klaim spesifik tentang penelitian terdahulu.
4. **Larangan Akses Direktori Arsip:**
   - **JANGAN PERNAH** mengakses, membaca, atau mencari berkas di dalam direktori `Archive` (seperti `../Laporan/.knowledge-base/Archive`).

Jika ditemukan perbedaan antara naskah skripsi, *knowledge base*, dan artefak data:
1. Jangan menyelaraskan atau memilih salah satu secara diam-diam.
2. Laporkan sumber yang bertentangan beserta lokasi baris/berkasnya dan dampaknya terhadap naskah *paper*.
3. Kerjakan bagian yang aman dan minta klarifikasi hanya jika konflik tersebut menghalangi keputusan substantif.

---

## 4. Gaya Penulisan Ilmiah (Adaptasi *Attention Is All You Need* — `1706.03762v7.pdf`)

Naskah di `Research/` wajib mengadopsi prinsip penulisan ilmiah yang padat, jernih, dan berbasis bukti sebagaimana dicontohkan oleh Vaswani et al. (`../1706.03762v7.pdf`):

1. **Pembukaan Langsung (*Direct, Zero-Fluff Opening*):**
   - Kalimat pertama pada *Abstract* dan *Introduction* harus langsung masuk ke paradigma teknis yang dikaji (misalnya penggunaan *Large Language Models* sebagai evaluator otomatis berpasangan / *pairwise LLM-as-a-Judge* dan tantangan reliabilitasnya).
   - Hindari kalimat pembuka generik seperti *"In recent years, artificial intelligence has grown rapidly..."* atau narasi populer yang tidak menambah informasi ilmiah.
2. **Ekonomi Bahasa dan Kepadatan Informasi (*Economy of Language*):**
   - Setiap paragraf harus memiliki satu fungsi argumen yang jelas. Hindari pengulangan gagasan yang sama dengan sinonim berbeda, kalimat meta (*"In this subsection, we will discuss..."* yang bertele-tele), serta klaim hiperbolis (*"revolutionary"*, *"undeniably"*, *"extremely significant"* tanpa dukungan uji statistik).
3. **Integrasi Prosa dan Formulasi Matematis (*Prose + Math Integration*):**
   - Seperti pada Section 3.2 di `1706.03762v7.pdf`, jelaskan mekanisme dan metrik evaluasi melalui kalimat pengantar yang ringkas, langsung diikuti persamaan bernomor (`equation` atau `align`), lalu definisikan setiap variabel/simbol secara tepat tepat setelah persamaan.
4. **Klaim Berbasis Data (*Data-Driven & Objective Claims*):**
   - Jangan menulis klaim kualitatif kabur seperti *"position bias is large"* atau *"prompt sensitivity affects the model"*. Nyatakan secara spesifik besaran angkanya (ketika hasil sudah tersedia), kondisi pengujiannya (`Qwen/Qwen3-32B`, 519 sampel `IndoPref`, urutan A–B vs. B–A, *prompt* P1–P3), serta rentang kepercayaannya (95% CI).
5. **Tabel Ringkasan Analitis dan *Caption* Mandiri (*Self-Contained Tables & Figures*):**
   - Gunakan paket `booktabs` (`\toprule`, `\midrule`, `\bottomrule`, `\cmidrule`) **tanpa garis vertikal** (seperti Table 1–4 pada `1706.03762v7.pdf`).
   - Setiap *caption* tabel dan gambar harus cukup jelas menjelaskan konteks metrik, satuan, atau konfigurasi sehingga pembaca memahami isi tabel/gambar tanpa harus menebak-nebak dari teks utama.
6. **Transparansi Variasi dan Keterbatasan (*Transparent Variations & Limitations*):**
   - Laporkan perbandingan antar-kondisi (urutan A–B vs. B–A dan *prompt* P1 vs. P2 vs. P3) beserta proporsi keluaran gagal (*invalid rate*) dan batasan eksperimen (satu model *open-weight* 32B dengan presisi `torch.bfloat16` tanpa kuantisasi, keluaran biner tanpa *Chain-of-Thought*) secara objektif.

---

## 5. Struktur Naskah dan Topologi Berkas (`Research/`)

Berbeda dengan laporan skripsi yang memisahkan subbab administratif (seperti Rumusan Masalah, Manfaat, Batasan, Hipotesis, dan Jadwal Penelitian menjadi subbab bernomor sendiri), naskah *preprint* disusun mengalir mengikuti struktur standar publikasi ML/NLP:

### Peta Direktori
- `Main.tex` — Berkas utama (*root document*) yang memuat `arxiv.sty`, `Pengaturan/Paket.tex`, `Pengaturan/Metadata.tex`, seluruh bagian di `Konten/`, serta bibliografi `Referensi/referensi.bib`.
- `arxiv.sty` — Berkas gaya tampilan *preprint* arXiv (**jangan diubah** kecuali diminta secara eksplisit).
- `Pengaturan/Paket.tex` — Deklarasi paket LaTeX (`amsmath`, `booktabs`, `graphicx`, `natbib`, `hyperref`, `cleveref`, dll.).
- `Pengaturan/Metadata.tex` — Judul `\title{...}`, blok penulis `\author{...}`, `\shorttitle`, dan metadata PDF `\hypersetup{...}`.
- `Aset/` & `Aset/Gambar/` — Direktori penyimpanan gambar/diagram (utamakan format vektor `.pdf` atau diagram TikZ).
- `Referensi/referensi.bib` — Basis data pustaka BibTeX.

### Struktur Bagian Naskah (`Konten/`)
Susunan berkas pada direktori `Konten/` mengikuti struktur 6 bab artikel penelitian empiris beserta *Abstract* dan bagian penutup:

1. **`Konten/Abstrak.tex` (`Abstract` & `\keywords`)**
   - Satu paragraf padat (150–200 kata) yang merangkum: (a) konteks & masalah reliabilitas *LLM-as-a-Judge* pada Bahasa Indonesia, (b) desain evaluasi faktorial $2 \times 3$ pada `Qwen/Qwen3-32B` menggunakan 519 sampel unik `IndoPref` (3.114 inferensi), (c) temuan kuantitatif utama untuk *human agreement*, *position bias*, dan *prompt sensitivity*, serta (d) implikasi utama.
2. **`Konten/Pendahuluan.tex` (`\section{Introduction}`, `\label{sec:introduction}`)**
   - Paragraf 1: Konteks *pairwise LLM-as-a-Judge* sebagai alternatif evaluasi preferensi manusia yang skalabel.
   - Paragraf 2: Masalah ketidakstabilan penilai (*position bias* saat urutan kandidat ditukar, *prompt sensitivity* saat instruksi diparafrase secara setara semantik, dan *kappa deflation* pada metrik kecocokan mentah).
   - Paragraf 3: Celah penelitian pada Bahasa Indonesia (minimnya kajian reliabilitas *LLM-as-a-Judge* non-Inggris; evaluasi awal pada `IndoPref` baru menguji akurasi satu arah tanpa mengisolasi *position bias* dan *prompt sensitivity*).
   - Paragraf 4: Ringkasan pendekatan (*one-factor-at-a-time* pada `Qwen/Qwen3-32B` lintas 2 urutan posisi $\times$ 3 formulasi *prompt* pada 519 sampel `IndoPref`) diikuti rincian **3 kontribusi utama** yang menjawab RQ1–RQ3.
3. **`Konten/Penelitian_Terkait.tex` (`\section{Related Work}`, `\label{sec:related_work}`)**
   - Sintesis tematik ringkas (bukan tabel *longtable* panjang seperti di skripsi) yang membahas kesesuaian dengan penilaian manusia, *position bias*, *prompt sensitivity*, serta evaluasi LLM multibahasa dan Bahasa Indonesia.
   - Dapat dilengkapi 1 tabel perbandingan ringkas bergaya `booktabs` yang memosisikan penelitian ini terhadap studi kunci terdahulu.
4. **`Konten/Metodologi.tex` (`\section{Methodology}`, `\label{sec:methodology}`)**
   - Menjelaskan formulasi tugas, desain eksperimen, prapemrosesan 519 sampel unik `IndoPref` (10 domain) beserta protokol pertukaran urutan A–B dan B–A, serta 3 formulasi *prompt* Bahasa Indonesia yang setara secara semantik (P1–P3).
   - Merinci konfigurasi inferensi `Qwen/Qwen3-32B` (`torch.bfloat16` tanpa kuantisasi, `do_sample=False`, *non-thinking mode*, ekstraksi regex, dan pencatatan *invalid rate*), definisi metrik evaluasi, serta uji $\chi^2$ McNemar.
5. **`Konten/Hasil.tex` (`\section{Results}`, `\label{sec:results}`)**
   - Melaporkan hasil kuantitatif RQ1 berupa *Accuracy* dan Cohen's $\kappa$ beserta 95% CI terhadap preferensi manusia.
   - Melaporkan hasil RQ2 (H1) berupa *Position Consistency*, *Preference Flip Rate*, *First-Position Preference Rate*, dan uji McNemar.
   - Melaporkan hasil RQ3 (H2) berupa *Prompt Consistency* 3-arah serta *Prompt Flip Rate* berpasangan (P1–P2, P1–P3, P2–P3).
6. **`Konten/Pembahasan.tex` (`\section{Discussion}`, `\label{sec:discussion}`)**
   - Membahas keterkaitan antarhasil eksperimen, perbandingan dengan penelitian terdahulu, implikasi praktis untuk evaluasi LLM berbahasa Indonesia, serta keterbatasan dan ancaman validitas.
7. **`Konten/Kesimpulan.tex` (`\section{Conclusion}`, `\label{sec:conclusion}`) dan `Konten/Ucapan_Terima_Kasih.tex` (`Acknowledgments`, `Author Contributions`, `Conflict of Interests`)**
   - Ringkasan padat jawaban atas ketiga pertanyaan penelitian dan arah pengembangan selanjutnya.

---

## 6. Konvensi Teknis LaTeX, Sitasi, dan Pemeriksaan Build

### Proteksi Template dan Paket
- **Jangan mengubah `arxiv.sty`** (margin, ukuran *font*, *header/footer*) kecuali diinstruksikan secara eksplisit oleh pengguna.
- Tambahkan paket baru di `Pengaturan/Paket.tex` hanya jika benar-benar dibutuhkan (misalnya `multirow`, `array`, atau `tikz` untuk diagram) dan pastikan tidak bentrok dengan `arxiv.sty`.
- Hapus penggunaan paket `\usepackage{lipsum}` dan teks `\lipsum[...]` setelah bagian naskah yang bersangkutan selesai ditulis dengan substansi penelitian asli.

### Sitasi dan Rujukan Silang
- Gunakan `natbib` dengan gaya `\bibliographystyle{unsrtnat}` yang sudah diatur di `Main.tex`:
  - Gunakan `\citep{kunci}` untuk sitasi dalam kurung, misalnya `\citep{zhengJudgingLLMasaJudge2023}`.
  - Gunakan `\citet{kunci}` untuk sitasi naratif sebagai subjek/objek kalimat, misalnya `\citet{wiyonoIndoPrefMultiDomainPairwise2025}`.
- Gunakan awalan label yang konsisten: `sec:` untuk *section*, `subsec:` untuk *subsection*, `eq:` untuk persamaan, `tab:` untuk tabel, dan `fig:` untuk gambar.
- Rujuk persamaan dengan `Equation~\eqref{eq:...}` (atau `\Cref{eq:...}`), tabel dengan `Table~\ref{tab:...}`, gambar dengan `Figure~\ref{fig:...}`, dan bagian dengan `Section~\ref{sec:...}`.
- Pastikan setiap kunci sitasi yang dipanggil di `Konten/*.tex` benar-benar terdaftar di `Referensi/referensi.bib` dengan metadata yang akurat (gunakan kunci yang selaras dengan `../Laporan/DaftarPustaka/Referensi.bib`).

### Urutan Kompilasi dan Verifikasi Wajib
Setiap kali selesai melakukan perubahan pada berkas `.tex` atau `.bib` di `Research/`, jalankan kompilasi penuh di direktori `C:\ReverseEngineering\LLMReliabilityPaper\Research`:

```powershell
Set-Location C:\ReverseEngineering\LLMReliabilityPaper\Research
pdflatex -interaction=nonstopmode Main.tex
bibtex Main
pdflatex -interaction=nonstopmode Main.tex
pdflatex -interaction=nonstopmode Main.tex
```

Setelah kompilasi selesai, **wajib** periksa:
1. **Log kompilasi (`Main.log` dan `Main.blg`):** Pastikan *exit code* `0`, tidak ada `LaTeX Warning: Citation ... undefined`, tidak ada `Reference ... undefined`, tidak ada `Empty bibliography`, dan perbaiki `Overfull \hbox` yang menyebabkan teks atau tabel melewati batas margin kanan.
2. **Tampilan visual (`Main.pdf`):** Periksa halaman yang berubah pada `Main.pdf` untuk memastikan tata letak tabel, rumus, gambar, dan pergantian halaman rapi serta tidak mengalami *overflow*.

---

## 7. Batas Ruang Lingkup dan Persetujuan

- Jangan mengubah pertanyaan penelitian (RQ1–RQ3), hipotesis (H1–H2), dataset (`IndoPref` 519 sampel), model (`Qwen/Qwen3-32B`), variasi *prompt* (P1–P3), maupun protokol evaluasi tanpa persetujuan eksplisit pengguna.
- Untuk perubahan struktural besar (seperti menambah/menghapus berkas di `Konten/` atau mengubah susunan `Main.tex`), sampaikan rencana singkat terlebih dahulu sebelum mengeksekusi perubahan.
- Jangan menimpa atau menghapus artefak data eksperimen.

---

## 8. Pelaporan Hasil Pekerjaan

Setiap selesai mengerjakan tugas pada `Research/`, laporkan secara ringkas dalam Bahasa Indonesia:
- Berkas yang dibuat atau diubah beserta tujuan perubahannya;
- Perintah kompilasi dan pemeriksaan visual/log yang benar-benar telah dijalankan beserta hasilnya;
- Bagian yang masih berupa kerangka/*placeholder* (misalnya menunggu angka hasil eksperimen Bab IV) atau membutuhkan keputusan penulis;
- Status pekerjaan secara jujur: bedakan antara **draf dibuat**, **sumber/bukti diperiksa**, **hasil teknis (kompilasi PDF) diuji**, dan **disetujui pengguna/pembimbing**.
