# 🎵 Multimodal Music Emotion Recognition

### Anggota Kelompok 2

| No | NIM | Nama |
| :---: | :---: | :--- |
| 1 | 120140086 | Reza Chairul Manam |
| 2 | 122140026 | Muhammad Rafif Vivaldi |
| 3 | 122140079 | Cornelius Linux |
| 4 | 122140087 | Festus Mikhael |
| 5 | 122140093 | Chandra Budi Wijaya |
| 6 | 122140144 | Dwi Arthur Revangga |

Project ini bertujuan untuk memprediksi emosi dari musik menggunakan pendekatan Multimodal Deep Learning. Model ini menggabungkan tiga modalitas data sekaligus:

1. Audio (MP3) - Diekstrak menggunakan fitur MFCC & RMS.
2. Lirik (TXT) - Diproses menggunakan pre-trained XLNet.
3. MIDI (MID) - Diekstrak fitur statistik musik (tempo, pitch, velocity).

## 📊 Hasil Model

Model terbaik saat ini menggunakan arsitektur ResNet1D (Audio) + Simple Fusion dengan performa:

1. Akurasi Validasi: ~40.9% di Epoch 14

![Akurasi](assets/akurasi.png)

2. Loss: Konvergen di angka ~1.3

![Training Loss](assets/training_loss.png)

3. Confusion Matrix

![Confusion Matrix](assets/confusion_matrix.png)
