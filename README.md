Analisis Ulasan Pengguna GTA VI

Proyek ini menganalisis ulasan pengguna GTA VI dan membangun model untuk menebak kelompok skor (rendah, sedang, tinggi) dari teks ulasan dan platform. Datasetnya GTA VI User Reviews dari Kaggle.

1. Proses analisis

a.Membersihkan data dari duplikat dan nilai kosong.

b.Melabeli sentimen (positif, negatif, netral) berdasarkan daftar kata kunci.

c.Memvisualisasikan sentimen, persentase platform, dan sebaran skor, serta memeriksa tanggal ulasan.

d.Mengelompokkan skor: rendah (4 ke bawah), sedang (di atas 4 sampai 7), dan tinggi (di atas 7).

e.Mengubah teks menjadi fitur dengan TF-IDF dan platform dengan one-hot encoding.

f.Melatih Random Forest dengan 80% data latih dan 20% data uji.

2. Hasil model

Akurasinya 82,5% pada 10.277 data uji, dibanding sekitar 51% jika semua ulasan ditebak "rendah".

Rendah	79%	(precision) 94% (recall) 5.227 (data uji)

Sedang	96% (precision) 3% (recall)	 769 (data uji)

Tinggi	88% (precision)	83% (recall) 4.281 (data uji)

3. Temuan utama

Model cukup baik mengenali ulasan berskor rendah dan tinggi.
Kelas sedang hampir tidak dikenali: hanya 22 dari 769 yang tertebak benar. Jumlah datanya jauh lebih sedikit daripada kelas lain, dan ini kemungkinan salah satu penyebabnya.
