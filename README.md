# StrukturData-Q1-2501010017-AnakAgungGedeAnomRanggaPratama-A

1. Array bisa mengakses elemen dengan sangat cepat dalam O(1) karena datanya tersusun berurutan di memori, jadi alamatnya bisa langsung dihitung, sedangkan pada Singly Linked List butuh waktu O(n) karena datanya tidak berurutan dan harus dicek satu per satu dari awal.

2. Linked List lebih unggul dikarenakan untuk proses menambah atau menghapus data,  di bagian awal atau tengah, hanya cukup mengubah pointer tanpa perlu menggeser elemen lain seperti yang terjadi pada array yang memakan waktu O(n).

3. Pada Doubly Linked List, setiap node memiliki data serta dua pointer yaitu next dan prev, sehingga memang membutuhkan memori lebih besar, tetapi membuat proses penelusuran dan pengolahan data jadi lebih fleksibel karena bisa dilakukan dua arah.

4. Circular Linked List berbeda dari linked list biasa karena bagian akhirnya tidak bernilai null, melainkan kembali ke awal (head), sehingga membentuk lingkaran yang cocok digunakan pada sistem seperti round robin.

5. Pada Python, list adalah dynamic array yang akan memperbesar kapasitasnya saat penuh dengan membuat array baru dan menyalin data lama, sehingga operasi append umumnya terasa cepat (O(1) amortized) walaupun kadang bisa menjadi O(n).
