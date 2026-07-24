# CAMS Mental Health

Proyek ini menerapkan multi-task learning pada dataset Reddit CAMS untuk mendeteksi causal span dan mengklasifikasikan tingkat keparahan depresi. BERT dan DeBERTa digunakan sebagai encoder utama, sedangkan back-translation digunakan untuk menambah variasi data pelatihan.

## Fitur

- pembersihan dan normalisasi teks;
- preprocessing serta pembagian dataset;
- augmentasi data menggunakan back-translation;
- klasifikasi tingkat keparahan depresi;
- deteksi informasi penyebab dari teks;
- perbandingan single-task dan multi-task learning;
- perbandingan BERT dan DeBERTa;
- Focal Loss untuk menangani ketidakseimbangan kelas.

## Status

**NEEDS_REVISION**

Pipeline utama telah tersedia, tetapi class weights pada model multi-task belum berhasil dihitung. Class `MultiTaskDataset` menyimpan label sebagai `labels_task1` dan `labels_task2`, sedangkan fungsi training mencoba mengakses `labels_cause` dan `labels_severity`.

```text
Error computing class weights:
'MultiTaskDataset' object has no attribute 'labels_cause'
```

Error tersebut ditangkap oleh program sehingga training tetap berjalan tanpa class weights. Beberapa hasil evaluasi juga masih menunjukkan Macro F1 yang rendah, terutama pada konfigurasi DeBERTa. Logika atribut dataset dan parameter training perlu diperbaiki sebelum proyek dinyatakan **FINISHED**.

## Hubungan dengan proyek sebelumnya

Proyek ini merupakan **versi 2** dari [mental-health-cams-analysis](https://github.com/BINTANNG99/mental-health-cams-analysis). Versi terbaru mencakup hasil training dan evaluasi model, tetapi masih memerlukan perbaikan pada class weights dan optimasi performa.

## Struktur

```text
my-cams-project/
├── .gitignore
├── README.md
├── requirements.txt
├── main_notebook.ipynb
└── src/
```

Folder `src/` bersifat opsional dan dapat digunakan jika fungsi preprocessing, model, atau evaluasi dipisahkan dari notebook.

## Instalasi

```bash
pip install -r requirements.txt
```

## Menjalankan notebook

```bash
jupyter notebook main_notebook.ipynb
```

Model pretrained akan diunduh saat pertama kali dijalankan. GPU direkomendasikan karena proses back-translation dan training BERT/DeBERTa membutuhkan komputasi yang cukup besar.

## Data

Dataset CAMS tidak disertakan dalam repositori. File data perlu ditempatkan sesuai path pada notebook dan tetap mengikuti lisensi serta ketentuan dari penyedia dataset.
