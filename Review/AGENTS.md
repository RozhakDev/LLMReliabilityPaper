# AGENTS.md — Academic Literature Review Paper

## 1. Identitas dan Tujuan Proyek

Proyek ini bertujuan menyusun sebuah artikel ilmiah berbentuk **literature review** mengenai reliabilitas Large Language Model (LLM) yang digunakan sebagai evaluator atau *LLM-as-a-Judge*.

Artikel ini merupakan kajian terhadap penelitian-penelitian terdahulu. Tujuannya adalah memberikan pemahaman yang terstruktur mengenai perkembangan penelitian, pendekatan evaluasi, temuan, keterbatasan, dan tantangan dalam penggunaan LLM sebagai evaluator.

**Artikel ini bukan paper penelitian eksperimental dan bukan laporan skripsi.**

Tidak ada kewajiban membuat implementasi perangkat lunak, membangun model, menjalankan eksperimen baru, atau menghasilkan dataset baru. Kontribusi utama artikel berasal dari analisis kritis dan sintesis literatur yang telah dipublikasikan.

## 2. Ruang Lingkup Kajian

Pembahasan utama mencakup:

1. **Human Agreement:** kesesuaian keputusan LLM sebagai evaluator dengan penilaian manusia.
2. **Position Bias:** pengaruh urutan atau posisi kandidat jawaban terhadap keputusan evaluator.
3. **Prompt Sensitivity:** pengaruh formulasi, struktur, dan variasi prompt terhadap hasil evaluasi.
4. **Reliability and Consistency:** konsistensi, stabilitas, validitas, dan keterulangan penilaian LLM.
5. **Evaluation Challenges:** keterbatasan metodologi, bias, dan tantangan penggunaan LLM sebagai evaluator.

Kajian dapat mencakup berbagai bahasa, model, dataset, dan domain. Jangan membatasi pembahasan hanya pada Bahasa Indonesia karena fokus artikel adalah perkembangan LLM-as-a-Judge secara umum.

## 3. Acuan Struktur Artikel

Gunakan paper dosen berjudul *Review on Advancements in Artificial Intelligence and its Applications in Sports* sebagai acuan utama gaya penyusunan dan struktur artikel.

Struktur yang diutamakan:

- Abstract
- Keywords
- I. Introduction
- II. Methods
  - Search Strategy
  - Database
  - Eligibility Criteria
  - Klasifikasi atau pengelompokan penelitian jika diperlukan
- III. Results and Discussion
- IV. Future Challenges
- V. Conclusion
- References

Struktur dapat disesuaikan jika diperlukan, tetapi jangan mengubah karakter artikel menjadi laporan eksperimen atau implementasi.

Jangan mengklaim menggunakan *systematic literature review* apabila proses pencarian, seleksi, dan pelaporan literatur belum memenuhi prosedur yang sesuai.

## 4. Bahasa dan Gaya Penulisan

- Gunakan Bahasa Indonesia untuk komunikasi dengan pengguna, perencanaan, analisis, instruksi, dan laporan pekerjaan.
- Seluruh isi artikel yang dipublikasikan harus menggunakan Bahasa Inggris akademik.
- Gunakan gaya penulisan ilmiah yang natural, jelas, formal, dan presisi seperti artikel yang ditulis oleh peneliti berpengalaman.
- Utamakan kalimat yang efektif dan paragraf yang memiliki alur argumentasi jelas.
- Gunakan istilah teknis secara konsisten.
- Hindari bahasa yang kaku, repetitif, generik, berlebihan, atau terdengar seperti keluaran AI yang belum disunting.
- Hindari ungkapan pembuka yang tidak informatif, klaim bombastis, serta penggunaan kata sifat yang tidak didukung bukti.
- Jangan memaksakan kosakata rumit jika istilah yang sederhana lebih tepat.
- Jangan menerjemahkan kalimat Bahasa Indonesia secara harfiah ke Bahasa Inggris.
- Pastikan setiap paragraf memiliki fungsi akademik yang jelas dan terhubung secara logis dengan paragraf berikutnya.

## 5. Sumber Literatur dan Integritas Akademik

- Prioritaskan artikel jurnal, prosiding konferensi, dan sumber akademik primer.
- Baca isi paper, bukan hanya judul atau abstrak, apabila naskah lengkap tersedia.
- Periksa tujuan, metode, dataset, hasil, keterbatasan, dan kesimpulan berdasarkan sumber asli.
- Jangan mengarang judul, penulis, tahun, venue, DOI, kutipan, hasil, atau informasi bibliografis.
- Jangan menggunakan referensi hanya karena judulnya terlihat relevan.
- Bedakan hasil yang dilaporkan penulis dengan interpretasi hasil kajian.
- Pastikan setiap sitasi benar-benar mendukung pernyataan yang dirujuk.
- Gunakan format sitasi dan daftar pustaka secara konsisten sesuai template publikasi.
- Jika informasi tidak tersedia atau belum diverifikasi, nyatakan secara eksplisit.

## 6. Prinsip Analisis dan Sintesis

Jangan menyusun artikel sebagai kumpulan ringkasan paper satu per satu.

Lakukan sintesis dengan cara:

- Mengelompokkan penelitian berdasarkan tema.
- Membandingkan tujuan dan pendekatan penelitian.
- Menjelaskan persamaan dan perbedaan hasil.
- Mengidentifikasi pola temuan yang konsisten maupun bertentangan.
- Membandingkan metode, dataset, model evaluator, dan metrik.
- Mengidentifikasi keterbatasan penelitian.
- Menjelaskan perkembangan bidang dan tantangan yang masih terbuka.

Setiap kesimpulan umum harus memiliki dukungan dari penelitian yang relevan. Jangan mengklaim adanya research gap hanya karena belum menemukan artikel yang membahas suatu topik.

## 7. Pembagian Tugas Agent

Gunakan pembagian peran berikut jika orkestrasi multi-agent tersedia:

- **Research Coordinator:** mengelola ruang lingkup, daftar paper, pembagian pekerjaan, dan konsistensi hasil.
- **Literature Analyst:** membaca dan mengekstrak informasi dari setiap paper secara individual.
- **Synthesis Analyst:** membandingkan hasil antarpenelitian dan menyusun sintesis tematik.
- **Academic Writer:** menyusun draf artikel dalam Bahasa Inggris berdasarkan hasil analisis yang telah diverifikasi.
- **Academic Reviewer:** memeriksa argumentasi, akurasi ilmiah, keterlacakan sitasi, konsistensi istilah, dan kualitas bahasa.

Pembagian agent merupakan alat bantu. Orchestrator tetap bertanggung jawab memeriksa hasil akhir dan mencegah kesalahan yang terbawa dari agent lain.

## 8. Standar Kualitas Naskah

Sebelum menyelesaikan bagian artikel:

1. Pastikan pembahasan sesuai dengan ruang lingkup review.
2. Pastikan tidak ada klaim tanpa dukungan sumber.
3. Pastikan sintesis membandingkan penelitian, bukan hanya merangkum.
4. Pastikan istilah dan singkatan digunakan secara konsisten.
5. Pastikan bahasa Inggris natural, akademik, dan mudah dipahami.
6. Pastikan tabel, gambar, sitasi, dan daftar pustaka konsisten.
7. Pastikan tidak ada informasi yang dibuat-buat untuk melengkapi bagian yang kosong.

Jangan menyatakan artikel siap dipublikasikan hanya karena draf telah selesai. Kualitas akademik, kesesuaian template, dan keputusan penulis tetap harus diperiksa.

## 9. Prinsip Kerja

- Periksa berkas dan struktur proyek sebelum melakukan perubahan.
- Baca dan analisis paper satu per satu.
- Jangan membuat berkas tambahan yang tidak diperlukan.
- Jangan menulis seluruh artikel sebelum bahan literatur cukup dianalisis.
- Jangan mengubah ruang lingkup atau tujuan artikel tanpa persetujuan pengguna.
- Pertahankan pekerjaan yang telah dibuat dan jangan menimpa berkas penting tanpa izin.
- Laporkan pekerjaan secara singkat, jujur, dan berdasarkan tindakan yang benar-benar dilakukan.

**Tujuan akhir:** menghasilkan literature review berbahasa Inggris yang memiliki sintesis akademik kuat, struktur mengikuti acuan paper dosen, menggunakan sumber yang dapat diverifikasi, dan layak dikembangkan menjadi artikel ilmiah.