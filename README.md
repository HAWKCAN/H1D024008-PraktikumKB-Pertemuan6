# Praktikum Kecerdasan Buatan
Implementasi Perceptron dan Backpropagation dengan Python

## Identitas Mahasiswa
- Nama  : Fariz Rahman Syahida
- NIM   : H1D024008
- Shift KRS : C
- Shift Baru : G  

## Deskripsi
Repository ini berisi implementasi dua algoritma jaringan syaraf tiruan klasik menggunakan Python.

### 1. Perceptron (perceptron.py)
Menyelesaikan masalah logika OR menggunakan satu lapisan jaringan dengan fungsi aktivasi bipolar.
Bobot diperbarui dengan Delta Rule dan pelatihan berhenti jika SSE = 0 atau max epoch tercapai.

### 2. Backpropagation (backpropagation.py)
Menyelesaikan masalah logika XOR menggunakan jaringan 2-2-1 (input-hidden-output).
Menggunakan fungsi aktivasi tanh, pelatihan berhenti jika SSE < target error atau max epoch tercapai.

## Struktur File
- perceptron.py            - Implementasi Perceptron (masalah OR)
- backpropagation.py       - Implementasi Backpropagation (masalah XOR)
- HasilPerceptron.txt      - Log hasil pelatihan Perceptron
- hasilBackpropagation.txt - Log hasil pelatihan Backpropagation
