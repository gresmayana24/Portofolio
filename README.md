
Analisis Siklus Akuntansi Perusahaan Dagang (Step by Step)

Repository ini berisi simulasi siklus akuntansi lengkap perusahaan dagang, mulai dari transaksi awal hingga menjadi laporan keuangan akhir periode.

Project ini menunjukkan bagaimana setiap transaksi bisnis diproses secara sistematis agar menghasilkan data keuangan yang akurat, rapi, dan dapat digunakan untuk pengambilan keputusan.

Apa Itu Siklus Akuntansi?

Siklus akuntansi adalah rangkaian tahapan pencatatan keuangan yang dilakukan perusahaan secara berulang pada setiap periode (bulanan/tahunan).

Tujuan utamanya adalah mengubah transaksi harian menjadi laporan keuangan yang informatif dan dapat dipercaya.

Tahapan Siklus Akuntansi Secara Lengkap

**1. Identifikasi Transaksi Keuangan**
Penjelasan:
Tahap pertama adalah mengumpulkan seluruh transaksi yang terjadi dalam kegiatan usaha.

Contoh Transaksi:
- Pemilik menyetor modal
- Membeli persediaan barang dagang
- Menjual barang ke pelanggan
- Membayar gaji karyawan
- Membayar listrik dan sewa
- Fungsi Tahap Ini:
- Menentukan transaksi mana yang perlu dicatat
- Memastikan transaksi memiliki bukti pendukung
- Menjadi dasar pencatatan akuntansi
Output:
Invoice, kwitansi, nota, mutasi bank, bukti kas keluar/masuk.

**2. Analisis Transaksi**
Penjelasan:
Setelah transaksi dikumpulkan, dilakukan analisis akun apa saja yang terpengaruh dan apakah masuk sisi debit atau kredit.

Contoh:
Pembelian peralatan tunai Rp10.000.000

Peralatan bertambah → Debit
Kas berkurang → Kredit
Fungsi Tahap Ini:
Menentukan jurnal yang benar
Mencegah salah klasifikasi akun
Menjaga keseimbangan debit dan kredit

**3. Pencatatan ke Jurnal Umum**
Penjelasan:
Semua transaksi dicatat secara urut berdasarkan tanggal ke jurnal umum.

Fungsi Jurnal Umum:
Mencatat transaksi secara kronologis
Menjadi sumber utama pembukuan
Mempermudah audit trail transaksi
<img width="1076" height="238" alt="image" src="https://github.com/user-attachments/assets/ab01e4bd-987d-4188-a8de-0c5363c4c740" />

**4. Posting ke Buku Besar**
Penjelasan:
Setelah jurnal dibuat, masing-masing akun dipindahkan ke buku besar.

Fungsi Buku Besar:
Mengetahui saldo tiap akun
Melihat mutasi akun secara detail
Dasar penyusunan neraca saldo
Contoh Akun:
Kas
Persediaan
Piutang
Utang
Modal
Penjualan
Beban Gaji

Output:
BUKU BESAR.xlsx

**5. Menyusun Neraca Saldo**
Penjelasan:
Saldo akhir seluruh akun dikumpulkan dalam satu daftar.

Fungsi Neraca Saldo:
- Mengecek apakah total debit = total kredit
- Menemukan kesalahan posting
- Dasar jurnal penyesuaian

Jika Tidak Seimbang:
Berarti ada kesalahan input, posting, atau nominal.

**6. Membuat Jurnal Penyesuaian**
Penjelasan:
Di akhir periode, beberapa akun harus disesuaikan agar sesuai kondisi sebenarnya.

Contoh Penyesuaian:
- Sewa dibayar dimuka yang sudah terpakai
- Penyusutan peralatan
- Beban gaji yang belum dibayar
- Pendapatan yang masih harus diterima
- HPP barang terjual

Fungsi:
- Menggunakan basis akrual
- Menampilkan laba yang realistis
- Menampilkan kewajiban dan aset sebenarnya
  
**7. Menyusun Neraca Saldo Setelah Penyesuaian**
Penjelasan:
Setelah jurnal penyesuaian diposting, dibuat neraca saldo baru.

Fungsi:
Menjadi dasar final laporan keuangan
Memastikan akun sudah diperbarui

**8. Menyusun Laporan Keuangan**
Tahap utama dari seluruh siklus akuntansi.

A. Laporan Laba Rugi
Menunjukkan:

**Pendapatan - Beban = Laba Bersih**

Fungsi:
Mengukur performa usaha
Menilai profitabilitas bisnis

B. Neraca
Menunjukkan posisi:

**Aset = Liabilitas + Modal**

Fungsi:
Mengetahui kekayaan perusahaan
Menilai kesehatan keuangan

C. Perubahan Modal
Menunjukkan perubahan modal pemilik selama periode.

Fungsi:
Mengetahui kenaikan/penurunan ekuitas

**9. Jurnal Penutup**
Penjelasan:
Akun nominal ditutup ke modal.

Akun yang Ditutup:
Pendapatan
Beban
Prive (jika ada)

Fungsi:
Mengembalikan saldo akun nominal ke nol
Memulai periode baru

**10. Neraca Saldo Setelah Penutupan**
Penjelasan:
Memastikan akun permanen masih seimbang setelah penutupan.

Fungsi:
Validasi akhir siklus akuntansi

<img width="1093" height="591" alt="image" src="https://github.com/user-attachments/assets/0f25d25b-a01c-41fa-bb6f-1c87f344331f" />

Selain pencatatan jurnal umum, project ini juga menggunakan rumus **FILTER / filtered** tools di Excel untuk memindahkan data transaksi dari jurnal umum ke buku besar secara otomatis.
Metode ini membuat proses pembukuan menjadi lebih cepat, akurat, dan efisien karena tidak perlu melakukan input transaksi dua kali.

Inovasi Sistem yang Digunakan
Auto Posting dari Jurnal Umum ke Buku Besar
Penjelasan:
Pada sistem manual, setelah transaksi dicatat di jurnal umum, staf akuntansi biasanya harus memindahkan ulang setiap transaksi ke buku besar akun satu per satu.

Dalam project ini, proses tersebut diotomatisasi menggunakan fitur:

FILTER
Lookup Formula
Dynamic Array Excel
Referensi antar sheet

Sehingga ketika jurnal umum diisi, data buku besar akan terupdate otomatis.

Mengapa Ini Penting?
<img width="886" height="290" alt="image" src="https://github.com/user-attachments/assets/830d0f07-d301-4242-81a0-daff3c8c4cf5" />

<img width="949" height="325" alt="image" src="https://github.com/user-attachments/assets/dae6dc6a-8e72-4ad7-8745-ff0bc7214694" />

Contoh Cara Kerja Rumus FILTER

Saat akun Kas dipilih di sheet buku besar, maka Excel otomatis menarik seluruh transaksi akun Kas dari jurnal umum.

Contoh Formula:
**=FILTER(JurnalUmum!A:F,JurnalUmum!B:B="Kas")**

Artinya:
- Mengambil data dari sheet jurnal umum
- Menampilkan hanya transaksi akun Kas
- Update otomatis jika jurnal bertambah

**Tools Used**
Microsoft Excel
FILTER Formula
Dynamic Ledger System
Accounting Cycle Method

**Author**
GRES MAYANA NAGATRI
