**Nama:** Adellia Rezqi Salmabillah
**NIM:** 312410395
**Kelas:** TI.24.A.3
**Dosen Pengampu:** Agung Nugroho, S.Kom., M.Kom. 


# Praktikum CSS Dasar

Repository ini berisi hasil praktikum mata kuliah **Pemrograman Web** dengan topik **CSS Dasar**.  
Pada praktikum ini dilakukan eksperimen penggunaan **CSS Internal, Inline, dan Eksternal**, serta penerapan **Selector (Element, ID, Class)** dengan desain tema **biru & putih**.

---

## Langkah Praktikum

### 1. Membuat File HTML
Pertama, dibuat file `index.html` yang berisi struktur dasar HTML dengan `<header>`, `<nav>`, dan `<section>` untuk menampilkan konten utama.

### 2. Menambahkan CSS Internal
CSS dituliskan langsung di dalam file `index.html` menggunakan tag `<style>`.  
Dekorasi menggunakan warna pink, putih, serta font **Comic Sans MS** agar terlihat lucu.

### 3. Menambahkan Selector
- **Element Selector** : `h1 { color: blue; }` → mengatur semua elemen `<h1>`.  
- **ID Selector** : `#intro h1 { color: green; }` → lebih spesifik pada `<h1>` di dalam elemen dengan id `intro`.  
- **Class Selector** : `.button { ... }` → digunakan untuk tombol agar memiliki gaya khusus.

### 4. Uji Coba Specificity
Dilakukan percobaan **CSS Specificity**:
- Inline CSS > Internal CSS > Eksternal CSS.  
- ID Selector lebih kuat daripada Class Selector.  
- `!important` dapat mengoverride semua aturan.

### 5. Tampilan Akhir
Tampilan akhir memiliki:
- Header dengan judul berwarna pink.  
- Navigasi dengan background pink pastel dan teks putih.  
- Konten dengan background putih, border pink dashed, serta tombol lucu berwarna pink.  
- Font menggunakan **Comic Sans MS** agar terlihat playful.  

## Hasil Praktikum

Tampilan halaman web setelah diberi CSS:

![Tampilan Praktikum](hasil praktikum.png)


---

## Pertanyaan dan Jawaban

### 1. Eksperimen dengan CSS Cheat Sheet
Saya mencoba mengubah background, padding, font-family, border, dan warna teks. Hasilnya tampilan menjadi lebih menarik dan konsisten dengan tema biru & putih.

### 2. Perbedaan `h1 {...}` dengan `#intro h1 {...}`
- `h1 {...}` berlaku untuk semua elemen `<h1>` di halaman.  
- `#intro h1 {...}` hanya berlaku pada `<h1>` yang ada di dalam elemen dengan `id="intro"`.  
Jadi, ID lebih spesifik dan akan menimpa aturan umum.

### 3. Internal, Eksternal, dan Inline CSS
Urutan prioritasnya:
- Inline CSS (paling kuat)  
- Internal CSS  
- Eksternal CSS (paling lemah)  

Contoh:
```html
<p style="color:red;">Teks ini selalu merah meskipun ada aturan internal/eksternal</p>